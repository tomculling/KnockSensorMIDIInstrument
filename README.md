# Knock-Sensor MIDI Instrument

A pair of Max4Live devices that detect knocks on a contact-mic'd djembe and converts them into MIDI notes. Built for *Stresshead Fringe Science 2 (and/or "Terry Davis Music")*, part of Tom Culling's portfolio *A Portfolio of Interactive Electronic Music*. Used with Djembe A in the piece's setup.

## Overview

A piezoelectric contact microphone is mounted inside the djembe, fixed to the wood near the skin (rather than the skin itself) so as not to alter the instrument's acoustic sound. The resulting signal is routed into this M4L device, which polls the incoming amplitude against a set threshold to detect knocks.

When a knock is detected, the device generates two MIDI notes:

- **"Always" note** — a MIDI note is generated every time a knock is detected. Pitch, velocity and note length are set by the user in the UI (not affected by knock strength).
- **Banded note** — a second MIDI note is generated every time a knock is detected, weighted by the incoming signal's amplitude, which is divided into 8 bands. The pitch of each band is set by the user in the UI. A `live.toggle` is shown for each band in the GUI, lighting up to indicate when that band's note is being sent.

## Known Issues

- **Notes sent on every UI edit:** every time a MIDI note number is changed in the UI, it is sent immediately. When a numbox is dragged up or down, this causes a cluster of intermediate notes to be sent in quick succession, since there is no corresponding "note off" message for each one.
  *Planned fix: store the note numbers in a list and index into it, rather than sending every intermediate value as the numbox is dragged.*

- **Threshold setting restricts available notes:** the threshold setting affects which MIDI notes are reachable. For example, if the threshold is set halfway, only the top half of the notes become available.
  *Planned fix: divide the range between the threshold and the maximum value into 8 bands, rather than dividing the whole 0–max range, so all notes remain available regardless of the threshold setting.*

## Repo Contents

- 2 Max4Live devices (`.amxd`) for knock detection and MIDI note generation.

## Background

This device is one part of a wider knock-sensor djembe setup — a second device (see the companion **Knock-Sensor Tempo Tapper** repo/README) uses a second djembe to drive Ableton's tap tempo function. For full context on the piece and how these devices fit into the wider tech setup, see the [Research Catalogue exposition](https://www.researchcatalogue.net/view/4714086/4769502#tool-4788344).

## Contact

Tom Culling — tomcullingcomposer@gmail.com

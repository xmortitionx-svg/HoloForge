# HoloForge

**Giving Light a Shape.**

HoloForge is an open-source toolkit for creating, decoding, simulating, and reverse-engineering holographic POV (Persistence of Vision) displays.

The project began with a rescued commercial single-arm hologram fan display that used proprietary `.bin` animation files. The long-term goal is to build a general-purpose editor, simulator, decoder, and encoder for hologram fan displays and similar LED persistence-of-vision hardware.

## Current Goals

- Analyze proprietary `.bin` files.
- Decode known hologram fan formats.
- Build fan/display profiles.
- Simulate spinning LED fan output.
- Export calibrated `.bin` files for supported hardware.
- Eventually provide a full GUI creation suite.

## Tagline

> Giving Light a Shape.

## Project Status

Early alpha / reverse-engineering stage.

## Quick Start

```bash
python -m pip install -r requirements.txt
python tools/holoforge_info.py "samples/original_bin/New fraZil.bin"
python tools/holoforge_analyze.py "samples/original_bin/New fraZil.bin" analysis_results
python tools/holoforge_bitplane.py "samples/original_bin/New fraZil.bin" bitplane_results
```

## Important Note

Do not commit copyrighted/proprietary commercial content unless you have permission. Sample files should be kept local unless they are safe to publish.

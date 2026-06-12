# Research: sources/linux/arch/x86/boot/video-bios.c

## Purpose
Implements probing and mode-setting for plain BIOS text modes beyond the built-in VGA special modes. It treats these scans as potentially unsafe and only exposes them after explicit user request.

## Important APIs/Data Structures
- `bios_set_mode` and `set_bios_mode` invoke INT 10h AH=0 to switch to a conventional BIOS mode and then verify the result.
- `bios_probe` walks BIOS mode numbers `0x14` through `0x7f`, filters modes that are already known or clearly not text, and records matching candidates in a `mode_info` list.
- Static `video_bios` registers the BIOS-mode card driver with `.unsafe = 1`.

## Control Flow
When the user explicitly asks for a wider scan, `bios_probe` allocates mode-list storage from the heap, then iterates candidate BIOS modes. Each successful mode switch is checked through VGA attribute, graphics-controller, and cursor-location state to heuristically reject graphics modes. Accepted text modes are saved as `VIDEO_FIRST_BIOS + mode`, and the original mode is restored before returning.

## Dependencies
Depends on BIOS video calls, heap allocation macros, VGA register helpers from `video.h`, and generic mode-selection infrastructure from `video-mode.c`.

## Integration Points
This file plugs into the shared `struct card_info` registry consumed by `probe_cards`, `display_menu`, and `set_mode`. Its modes only appear after the user enters the `scan` flow in the setup menu.

## Risks
The probe is explicitly marked unsafe because it flips many BIOS modes speculatively and infers text capability heuristically. BIOSes that lie or have side effects may leave the display in a bad state even though the code tries to restore the original mode.

## Test/Build Signals
Build signal is registration of the `video_bios` card driver. Runtime signal is optional discovery of extra text modes during a manual scan, with the original mode restored afterwards.

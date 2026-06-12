# Research: sources/linux/arch/x86/boot/video.h

## Purpose
Defines the core data structures, constants, and helper macros shared by the setup video subsystem.

## Important APIs/Data Structures
- Mode-number namespaces such as `VIDEO_FIRST_BIOS`, `VIDEO_FIRST_VESA`, and the special `VIDEO_80x*` constants standardize how callers address video modes.
- `struct mode_info` describes one candidate mode, while `struct card_info` describes a video driver plus its probed mode list.
- `__videocard` places `card_info` instances into the `.videocards` linker section.
- Inline helpers `in_idx`, `out_idx`, and `tst_idx` abstract indexed VGA register access.

## Control Flow
There is no runtime control flow here. The header defines how video drivers register themselves, how the shared dispatcher interprets mode numbers, and how low-level VGA register probes are issued.

## Dependencies
Depends only on basic Linux integer types and the setup I/O macros already in scope through consumers.

## Integration Points
Every video source in `arch/x86/boot` includes this header, and `video-mode.c` relies on the linker-section registration model it defines.

## Risks
Changing mode-number conventions or the `card_info` layout would ripple through all video drivers and menu code. The inline register helpers also trust callers to supply correct port/index ordering.

## Test/Build Signals
Build signal is successful linker-section aggregation of all `__videocard` definitions. Runtime signal is consistent mode numbering and driver discovery across the video subsystem.

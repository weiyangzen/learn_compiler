# Research: sources/linux/arch/s390/boot/ipl_data.c

## Purpose
This file defines the static IPL lowcore image placed in the .ipldata section. Its job is to describe the initial PSW and CCW programs that let firmware or the IPL device load the rest of the decompressor image and then enter the startup code.

## Important APIs/Data Structures
The key data structure is struct ipl_lowcore, a layout-specific bundle of the initial PSW, read CCWs, continuation CCW program, and default new-PSW values. The main local object is the static ipl_lowcore instance, which is marked used and placed in .ipldata so the linker keeps it at the expected absolute offset.

## Control Flow
There is no executable C control flow here; the runtime effect comes from hardware interpreting the serialized lowcore and CCWs before C code runs. The object encodes which image chunks are read, where they land in memory, and which PSW or handler address gets control next.

## Dependencies
It depends on ptrace and channel-I/O structures, asm offsets for lowcore PSW locations, and jump_to_kernel/startup symbols referenced in the lowcore initializer. The layout is also consumed by the boot linker script and the assembly head path.

## Integration Points
head.S expects this .ipldata payload to satisfy the documented IPL loading sequence. External tools such as file can also recognize s390 images partly because these initial CCWs and filler bytes are present in the expected form.

## Risks
This is pure protocol data, so mistakes are catastrophic and hard to diagnose. Any mismatch between the encoded addresses, the linked image layout, and the entry symbols can break IPL before software logging is available.

## Test/Build Signals
The object is validated structurally by linking into the .ipldata section and behaviorally by successful IPL. The comments explicitly document compatibility expectations with hardware boot flow and tooling that identify s390 kernel images.

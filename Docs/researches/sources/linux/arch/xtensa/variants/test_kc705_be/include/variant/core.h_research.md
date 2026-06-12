# Research: sources/linux/arch/xtensa/variants/test_kc705_be/include/variant/core.h

## Purpose
This generated header defines the `test_kc705_be` Xtensa core configuration. It targets a big-endian LX6.0.2-class FPGA/test variant with audio-oriented extensions and is the primary capability contract for the Linux port.

## Important APIs/Data Structures
- ISA macros advertise a big-endian, windowed-register core with `THREADPTR`, boolean registers, coprocessor support, MAC16, and the HiFi2/HiFi2EP package enabled.
- Cache macros describe 16 KiB I-cache and 16 KiB D-cache, 32-byte lines, writeback D-cache, and enabled prefetch support.
- Interrupt/vector metadata provides 22 interrupts, 3 timers, high-priority interrupts, NMI, and reset/exception vectors rooted at `0xFE000000` and the `0x00002000`-`0x000023C0` range.
- MMU metadata describes the autorefill TLB layout used by low-level memory-management code.

## Control Flow
There is no runtime logic in the file. The macros drive compile-time specialization: arch code enables big-endian paths, includes coprocessor/audio save support, uses the provided vector addresses, and configures cache/MMU behavior according to these constants.

## Dependencies
The header is consumed through the Xtensa config wrapper and must match the companion `test_kc705_be` `tie.h` and `tie-asm.h`, which describe both generic optional state and the AudioEngineLX coprocessor state.

## Integration Points
This variant is tightly integrated with audio-capable context-save logic because the core advertises HiFi2/HiFi2EP plus coprocessors. Its big-endian setting also affects platform drivers and generic MMIO code that branch on `XCHAL_HAVE_BE`.

## Risks
The combination of big-endian operation and audio coprocessor state makes this variant easy to mis-handle if code is copied from little-endian or non-HiFi targets. Any mismatch with the actual KC705 bitstream would surface in boot, interrupt entry, or DSP context handling.

## Test/Build Signals
Build-time signals include successful assembly of big-endian vector code and HiFi-aware save/restore code. Runtime signals include correct boot through the published vectors, correct prefetch/cache behavior, and stable preservation of audio coprocessor state during scheduling and exceptions.

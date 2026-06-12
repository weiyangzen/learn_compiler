# Research: sources/linux/arch/xtensa/variants/csp/include/variant/core.h

## Purpose
This is an auto-generated Xtensa core configuration header for the `csp` variant. It publishes the compile-time feature matrix that Linux, assembly stubs, cache code, interrupt code, and MMU code use to target this exact processor build.

## Important APIs/Data Structures
- The file is almost entirely `XCHAL_*` feature macros rather than callable APIs.
- ISA macros advertise a little-endian, windowed-register, LX6.0.2-class core with `THREADPTR`, boolean registers, coprocessor support, MAC16, external registers, and no HiFi package.
- Cache macros describe a 64 KiB I-cache, 16 KiB D-cache, 64-byte lines, writeback D-cache, and 16-byte data width.
- Interrupt/vector macros describe 22 interrupts, 3 timers, high-priority interrupt support, and reset/exception vectors rooted at `0xFE000000` and the `0x00002000`-`0x000023C0` range.
- MMU macros expose the TLB/autorefill geometry, including `XCHAL_ITLB_ARF_ENTRIES_LOG2` and `XCHAL_DTLB_ARF_ENTRIES_LOG2`.

## Control Flow
There is no runtime control flow in the file itself. The effective control flow is preprocessor-driven: kernel code branches on `XCHAL_HAVE_*` capabilities, picks vector addresses from this header, and sizes caches, TLBs, and interrupt tables from the provided constants.

## Dependencies
The header is meant to be included indirectly through `xtensa/config/core.h`. It is consumed by Xtensa HAL code, Linux arch code, low-level exception/interrupt assembly, and variant-specific `tie.h`/`tie-asm.h` companions.

## Integration Points
This header is the contract between the generated CPU description and the rest of the Xtensa Linux port. Its endianness, interrupt count, vector locations, and MMU parameters must align with platform code and the related `csp` TIE save-area headers.

## Risks
Because the file is generated, local edits are fragile and likely to be overwritten. Any mismatch between these constants and the actual FPGA or ISS configuration will cause subtle failures in exceptions, TLB handling, cache maintenance, or register-save logic.

## Test/Build Signals
Build success depends on arch code accepting the advertised features and vector layout. Useful signals are successful assembly of exception code, correct boot through the reset/exception vectors, and working interrupt/MMU behavior under an image built for the `csp` variant.

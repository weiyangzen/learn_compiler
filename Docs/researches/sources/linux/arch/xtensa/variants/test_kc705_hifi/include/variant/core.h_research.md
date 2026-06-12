# Research: sources/linux/arch/xtensa/variants/test_kc705_hifi/include/variant/core.h

## Purpose
This generated header defines the `test_kc705_hifi` Xtensa core configuration. It describes a little-endian LX5.0.4-class FPGA/test variant with HiFi3 support and serves as the compile-time hardware contract for the Xtensa Linux port.

## Important APIs/Data Structures
- ISA macros advertise a little-endian, windowed-register core with `THREADPTR`, boolean registers, coprocessor support, MAC16, and the HiFi3 package enabled.
- Cache macros describe 16 KiB I-cache and 16 KiB D-cache, 32-byte lines, writeback D-cache, and enabled prefetch support with 8-byte cache access size in the privileged section.
- Interrupt/vector metadata provides 22 interrupts, 3 timers, NMI, and reset/exception vectors rooted at `0xFE000000` and the `0x00002000`-`0x000023C0` range.
- MMU metadata includes autorefill TLB geometry and cache/MMU constants used by low-level arch code.

## Control Flow
The file is entirely compile-time metadata. Xtensa code consults these macros to specialize for little-endian operation, HiFi3 presence, vector placement, and the specific cache/MMU geometry of the KC705 HiFi test target.

## Dependencies
It is included through the Xtensa core-config wrapper and consumed by low-level assembly, cache code, MMU code, and IRQ code. Companion `tie.h` and `tie-asm.h` files are not part of this work item, so this report is limited to the core feature matrix published here.

## Integration Points
The main integration points are with audio-enabled Xtensa arch code that must recognize HiFi3 capability, with exception-entry code using the published vectors, and with generic MMIO/cache code that branches on endianness and cache geometry.

## Risks
Because only `core.h` is in scope here, consumers must ensure any companion TIE/save-area metadata used at build time actually matches this HiFi3-capable core. Confusing this target with the big-endian HiFi2 `test_kc705_be` variant would produce incorrect audio and endianness assumptions.

## Test/Build Signals
Build-time signals are successful assembly of the vector/MMU code with HiFi3-enabled feature checks. Runtime signals are correct boot through the advertised vectors, working interrupt/MMU behavior, and stable execution of audio-enabled workloads on the KC705 HiFi configuration.

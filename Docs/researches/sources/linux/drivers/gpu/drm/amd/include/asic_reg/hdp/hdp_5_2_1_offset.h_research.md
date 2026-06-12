# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_5_2_1_offset.h

## Purpose

`hdp_5_2_1_offset.h` defines the HDP 5.2.1 register offsets for the `hdp_hdpdec` address block at base address `0x3c80`. It is an offset-only register map used by AMD GPU driver code at compile time.

This file provides symbolic `regHDP_*` macros for register offsets and matching `*_BASE_IDX` macros. It does not provide bitfield definitions; a matching shift/mask header would be required for field-level programming.

## Important APIs/Data Structures

There are no functions or C data structures. The macro API includes:

- Include guard: `_hdp_5_2_1_OFFSET_HEADER`.
- Offset macros using the `regHDP_*` prefix.
- Companion base index macros, all set to `0`.

The register groups are:

- MMHUB level/unit ID registers at `0x0000` and `0x0001`.
- Nonsurface base and info registers at `0x0040` through `0x0042`.
- Surface write/read flag and clear registers at `0x00c4` through `0x00c7`.
- Nonsurface flag and clear registers at `0x00c8` and `0x00c9`.
- Host path, semaphore, debug, last surface hit, outstanding request, miscellaneous control, memory power control, MMHUB control, version, and clock control registers in the `0x00cc` through `0x00d8` area.
- MEMIO control/address/status/write-data/read-data registers at `0x00f6` through `0x00fa`.
- XDP direct-to-HDP register range from `regHDP_XDP_DIRECT2HDP_FIRST` at `0x0100` to `regHDP_XDP_DIRECT2HDP_LAST` at `0x0123`, including the flush and BAR update registers plus reserved slots.
- XDP P2P, mailbox, host/MC config, IPH config, P2P BAR, flush/status, sticky, BAR high address, framebuffer location, GPU IOV violation log, split IOV log 2, and MMHUB error registers up to `0x014a`.

This offset header omits `regHDP_READ_CACHE_INVALIDATE` and `regHDP_EDC_CNT`, both of which are present in some other HDP offset maps in this work item.

## Control Flow

There is no runtime control flow. The include guard is the only conditional structure.

External driver code controls register access sequences. This file supplies only the numeric offsets and base indices to those sequences.

## Dependencies

The header contains no `#include` directives. It depends on the C preprocessor and AMDGPU register access code that understands `regHDP_*` symbols.

A separate HDP 5.2.1 shift/mask header is not part of this work item. Consumers that need bitfields must include a compatible field-definition header from the same hardware generation.

## Integration Points

Integration points include:

- Version-specific HDP register access paths that use `regHDP_*` naming.
- Surface/nonsurface access flag handling.
- Host path programming through `regHDP_HOST_PATH_CNTL` and `regHDP_MISC_CNTL`.
- Memory power and clock setup through `regHDP_MEM_POWER_CTRL` and `regHDP_CLK_CNTL`.
- MEMIO command/status/data paths.
- XDP direct-to-HDP flush and P2P BAR/mailbox configuration.
- Diagnostics through `regHDP_DEBUG0`, `regHDP_XDP_STICKY`, `regHDP_XDP_GPU_IOV_VIOLATION_LOG`, `regHDP_XDP_GPU_IOV_VIOLATION_LOG2`, and `regHDP_XDP_MMHUB_ERROR`.

Relative to `hdp_5_0_0_offset.h`, this file switches from `mmHDP_*` to `regHDP_*`, keeps `regHDP_DEBUG0`, and drops `READ_CACHE_INVALIDATE` and `EDC_CNT`.

## Risks

- Shared HDP 5.x code cannot rely only on the major version. HDP 5.0.0 and 5.2.1 differ in macro prefix and register presence.
- Code that expects `READ_CACHE_INVALIDATE` or `EDC_CNT` will not compile against this header.
- Using a shift/mask header from the wrong HDP revision can compile if register names overlap but still program incorrect fields.
- `regHDP_XDP_MMHUB_ERROR` resides at `0x014a`, after the split IOV log registers. Older HDP 4.0-style assumptions about the error offset are unsafe.
- Reserved direct-to-HDP slots are exposed as named offsets but should not be treated as programmable controls.

## Test/Build Signals

Build validation should include compiling HDP 5.2.1 consumers with this exact header and checking that no missing `regHDP_*` symbols are referenced. Static review should ensure that a compatible shift/mask header is used for field operations.

Runtime signals on matching hardware include successful HDP bring-up, correct debug/version register access, completed XDP flushes, stable P2P mailbox/BAR programming, clean MEMIO status, and correct two-register IOV violation decoding.

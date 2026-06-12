# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_7_0_0_offset.h

## Purpose
This generated AMDGPU register header defines HDP 7.0.0 offsets for the `hdp_hdpdec` register block. The block base is recorded as `0x3c80`, and each register has a `regHDP_*` offset macro plus a matching `regHDP_*_BASE_IDX` macro set to `0`.

## Important APIs/Data Structures
- HDP 7.0.0 adds early MMHUB traffic-level and unit-id offsets: `regHDP_MMHUB_TLVL` and `regHDP_MMHUB_UNITID`.
- Non-surface aperture, surface flag, non-surface flag, semaphore, debug, last-hit, outstanding-request, host-path, miscellaneous, memory-power, clock, and MMHUB-control registers define the core HDP register window.
- `regHDP_XDP_BUSY_STS`, `regHDP_XDP_MMHUB_ERROR`, and `regHDP_XDP_MMHUB_ERROR_CLR` are placed in the low HDP status area before `regHDP_VERSION`.
- MEMIO offsets retain the indirect memory-I/O control, address, status, write-data, and read-data registers.
- The XDP direct-to-HDP range covers `regHDP_XDP_DIRECT2HDP_FIRST`, flush, BAR update, reserved slots 3 through 34, and `regHDP_XDP_DIRECT2HDP_LAST`.
- P2P, mailbox, memory-client, host, IPH, BAR, flush-status, sticky, check, high-BAR-address, framebuffer-location, and GPU IOV violation-log registers occupy the upper XDP portion.

## Control Flow
External driver code uses these offsets to address the HDP 7.0.0 hardware registers. Initialization and runtime flows typically program MMHUB traffic attributes, configure host and non-surface access, issue MEMIO or XDP direct-to-HDP operations, update P2P BAR mappings, poll status registers, and inspect or clear XDP/MMHUB errors. This file supplies only the addresses; ordering and polling behavior live in the consuming AMDGPU code.

## Dependencies
The offsets are version-specific to HDP 7.0.0 and should be paired with `hdp_7_0_0_sh_mask.h` for field definitions. The file depends on AMDGPU MMIO access infrastructure to combine base address, base index, and register offset. It has no C includes and relies on its include guard, `_hdp_7_0_0_OFFSET_HEADER`.

## Integration Points
- HDP 7.0.0 ASIC bring-up and register access tables.
- Host-path and MMHUB programming that uses traffic-level, unit-id, MMHUB-control, host-path, and clock offsets.
- XDP flush, P2P BAR, mailbox, and GPU IOV handling paths.
- Debugfs, reset, fault-analysis, and register-dump code that reads status, sticky, busy, violation, and MMHUB error registers.
- Virtualization or SR-IOV diagnostics that consume `regHDP_XDP_GPU_IOV_VIOLATION_LOG` and `regHDP_XDP_GPU_IOV_VIOLATION_LOG2`.

## Risks
- Several offsets differ from HDP 6.0.0, including host-path/outstanding-request placement and the addition of low XDP error registers; using the wrong version map can corrupt unrelated registers.
- `regHDP_XDP_MMHUB_ERROR_CLR` implies explicit clear behavior that must match the mask header and hardware semantics.
- Reserved direct-to-HDP offsets are address constants, not a promise that writes or reads are meaningful.
- Offset-only code cannot preserve reserved bits or interpret status fields without the matching mask header.

## Test/Build Signals
Compilation of HDP 7.0.0 users confirms that register names are available. Runtime signals include correct register dumps at base `0x3c80`, successful host and MMHUB setup, MEMIO completion, XDP flush completion, P2P BAR programming, and correct capture or clearing of MMHUB and GPU IOV violation status.

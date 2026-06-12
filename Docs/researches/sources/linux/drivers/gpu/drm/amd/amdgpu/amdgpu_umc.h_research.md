# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_umc.h

## Purpose

`amdgpu_umc.h` declares the shared AMDGPU UMC RAS interface. It provides address-conversion macros, topology iteration macros, EEPROM tagging encodings, callback contracts for UMC-specific RAS implementations, per-device UMC state, and public helpers for poison handling, ECC interrupt processing, page retirement, and MCA/PA translation.

## Important APIs/Data Structures

- `ADDR_OF_4KB_BLOCK()`, `ADDR_OF_8KB_BLOCK()`, `ADDR_OF_32KB_BLOCK()`, `ADDR_OF_256B_BLOCK()`, and `OFFSET_IN_256B_BLOCK()` encode UMC error-address block math.
- `LOOP_UMC_*` macros abstract iteration over UMC instances, channel instances, and node instances.
- `UMC_CHANNEL_IDX_V2`, `UMC_NPS_SHIFT`, and `UMC_NPS_MASK` document EEPROM encodings for global channel index and memory partition state.
- `struct amdgpu_umc_flip_bits` stores physical-address bit positions used to derive pages in a retirement row.
- `typedef umc_func` defines callbacks used by `amdgpu_umc_loop_channels()`.
- `struct amdgpu_umc_ras` embeds a RAS block object and version-specific callbacks for error-count query, address query, ECC status checks, address conversion, die-id extraction, flip-bit calculation, and MCA IPID parsing.
- `struct amdgpu_umc` stores topology counts, register offsets, retirement unit size, channel index table, active mask, RAS object, callback table, flip-bit state, and error-address count.

## Control Flow

UMC IP-version code fills `adev->umc` topology and callback fields during device setup. Generic RAS setup calls `amdgpu_umc_ras_sw_init()` and `amdgpu_umc_ras_late_init()`. Interrupt handlers call `amdgpu_umc_process_ecc_irq()` or UniRAS equivalents, which eventually query callbacks declared here. Poison events call the PASID-aware or generic poison handlers. Page retirement paths use address conversion callbacks to fill `ras_err_data` records and may request multiple pages in a row based on `retire_unit` and flip-bit metadata.

## Dependencies

- `amdgpu_ras.h` supplies RAS block objects, RAS data records, EEPROM records, and error type declarations.
- `amdgpu_mca.h` supplies MCA error typing and address concepts.
- PSP/TA RAS address query structures are referenced by conversion prototypes.
- The implementation in `amdgpu_umc.c` and UMC version files provide callback implementations.

## Integration Points

- RAS manager code uses `adev->umc.ras_if` and the embedded `ras_block`.
- Version-specific UMC files install `struct amdgpu_umc_ras` callbacks to make generic code hardware-aware.
- SMU/PSP error query and address translation paths consume `ta_ras_query_address_input` and output structures.
- Bad-page retirement and EEPROM handling use the retired-page/channel/NPS encodings defined here.
- Debug or service code can use `amdgpu_umc_loop_channels()` to execute callbacks over all active channels.

## Risks

- Address macros encode hardware assumptions about UMC error-address layout. Using the wrong block-size macro for a generation will retire incorrect pages.
- Topology loop macros read fields from `adev` directly and assume local variable names; misuse outside conventional UMC helpers can be fragile.
- EEPROM bit encodings use high bits of `retired_page`; future expansions must avoid colliding with saved records.
- Callback pointers are optional. Generic code must continue to null-check every callback before use.
- `retire_unit` and `flip_bits` directly influence how many pages are retired for one error; incorrect configuration can under-retire or over-retire memory.

## Test/Build Signals

- Build signal: UMC version files should compile after filling all required callback prototypes.
- Runtime signal: RAS initialization should set `adev->umc.ras_if` and register the block when `adev->umc.ras` is present.
- Topology signal: channel-loop users should visit every active node/UMC/channel tuple exactly once on harvested and non-harvested devices.
- Retirement signal: bad-page records should contain expected physical page frame, channel, and UMC identifiers after address conversion.

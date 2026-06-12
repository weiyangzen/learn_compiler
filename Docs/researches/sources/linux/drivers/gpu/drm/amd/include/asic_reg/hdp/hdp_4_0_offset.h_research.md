# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_4_0_offset.h

## Purpose

`hdp_4_0_offset.h` is a generated-style AMD GPU register offset header for the HDP 4.0 hardware block. It maps symbolic `mmHDP_*` register names to DWORD register offsets inside the `hdp_hdpdec` address block whose base address is documented as `0x3c80`. For every register offset macro, the file also provides a matching `*_BASE_IDX` macro, all set to `0`, which lets common register access helpers combine the register offset with the correct indexed MMIO aperture.

The file does not implement logic. Its purpose is to provide a stable compile-time contract between HDP 4.0 driver code and the hardware register map.

## Important APIs/Data Structures

There are no C functions, structs, or enums. The important API is the macro namespace:

- Include guard: `_hdp_4_0_OFFSET_HEADER`.
- Register offset macros: `mmHDP_MMHUB_TLVL`, `mmHDP_NONSURFACE_BASE`, `mmHDP_HOST_PATH_CNTL`, `mmHDP_MISC_CNTL`, `mmHDP_XDP_D2H_FLUSH`, `mmHDP_XDP_P2P_BAR0` through `mmHDP_XDP_P2P_BAR7`, and related `mmHDP_XDP_*` registers.
- Base index macros: each register has a companion `*_BASE_IDX` macro with value `0`.

The major register groups are:

- MMHUB path identity and traffic-level registers at offsets `0x0000` and `0x0001`.
- Nonsurface aperture base and configuration registers at `0x0040` through `0x0042`.
- Host path, semaphore, debug, cache invalidation, outstanding request, miscellaneous control, memory power, version, and clock registers in the `0x00c8` through `0x00d8` range.
- MEMIO command, address, status, and data registers at `0x00f6` through `0x00fa`.
- XDP direct-to-HDP, peer-to-peer mailbox/BAR, flush, busy, sticky, BAR high address, framebuffer location, GPU IOV violation, and MMHUB error registers from `0x0100` through `0x0149`.

## Control Flow

There is no runtime control flow. The only conditional structure is the include guard, which prevents duplicate macro definition when the header is included more than once in a translation unit.

The practical control sequence is external: driver code includes this offset header, includes or pairs it with the corresponding shift/mask header, and passes the `mmHDP_*` symbols into register read/write macros. The offset values are then compiled into MMIO access expressions.

## Dependencies

The header has no `#include` directives and depends only on the C preprocessor. It is intended to be consumed with other AMD GPU register infrastructure that understands the `mm*` naming convention and the `*_BASE_IDX` companion macros.

Its closest paired file in this work item is `hdp_4_0_sh_mask.h`, which defines bitfield shifts and masks for the same HDP 4.0 register names.

## Integration Points

This file integrates with HDP 4.0-specific AMDGPU code that programs or reads host data path registers. Likely access patterns include:

- Register access helpers that take a register macro plus base index.
- Initialization code that programs `HDP_HOST_PATH_CNTL`, `HDP_MISC_CNTL`, `HDP_MEM_POWER_LS`, `HDP_CLK_CNTL`, and MMHUB attributes.
- Cache and flush paths using `HDP_READ_CACHE_INVALIDATE`, `HDP_XDP_D2H_FLUSH`, `HDP_XDP_FLUSH_ARMED_STS`, `HDP_XDP_FLUSH_CNTR0_STS`, and `HDP_XDP_BUSY_STS`.
- Peer-to-peer and mailbox setup using the `HDP_XDP_P2P_*` registers.
- Error and virtualization diagnostics through `HDP_XDP_GPU_IOV_VIOLATION_LOG` and `HDP_XDP_MMHUB_ERROR`.

An important integration detail is that this file uses the older `mmHDP_*` prefix rather than the newer `regHDP_*` prefix found in some later HDP offset headers.

## Risks

- The offsets are hardware ABI constants. A wrong offset can direct MMIO operations to the wrong register and cause incorrect GPU initialization, cache coherency failures, or hangs.
- The register set differs from later HDP versions. For example, this HDP 4.0 map has `mmHDP_MEM_POWER_LS`, while newer maps use `HDP_MEM_POWER_CTRL`.
- This file lacks the surface read/write flag registers present in later HDP maps, so code sharing across versions must not assume those macros exist.
- `mmHDP_XDP_D2H_RSVD_*` names expose reserved locations. Driver code should avoid relying on reserved register behavior unless the hardware specification requires it.
- Because every base index is `0`, changing an address block or instance mapping elsewhere without regenerating this header could silently break access routing.

## Test/Build Signals

Useful signals are compile-time and hardware-facing rather than unit-test oriented:

- A kernel or AMDGPU build that includes HDP 4.0 code should compile without undefined `mmHDP_*` or duplicate macro warnings.
- The paired mask header should provide bitfield definitions for registers that need field-level programming.
- Runtime smoke signals would include successful GPU bring-up, cache flush completion, no stuck `HDP_XDP_BUSY_STS`, and no unexpected MMHUB or IOV violation logs on HDP 4.0 hardware.
- Static review should verify that consumers do not mix this `mmHDP_*` header with a different-generation `regHDP_*` offset header.

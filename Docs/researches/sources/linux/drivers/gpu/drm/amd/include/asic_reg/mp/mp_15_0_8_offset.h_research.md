# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_8_offset.h

## Purpose

This generated AMDGPU register header gives symbolic offsets for the MP 15.0.8 management-processor register blocks. It is an address map, not executable code: consumers include it so register access code can refer to stable macro names such as `regMP1_SMN_C2PMSG_0` instead of embedding numeric offsets.

The file covers SMN-decoded MP1 and MPASP mailbox/control areas plus several public CRU/MMIO firmware-flag registers for MP RAS, IFOE, MP1, and MPIO blocks. Each offset macro is paired with a `_BASE_IDX` macro that selects the register base aperture used by the AMDGPU register accessor layer.

## Important APIs/Data Structures

- Include guard: `_mp_15_0_8_OFFSET_HEADER`.
- Offset macros use the `reg...` naming style, for example `regMP1_SMN_C2PMSG_0 0x0040`.
- Base-index macros mirror each offset macro, for example `regMP1_SMN_C2PMSG_0_BASE_IDX 2`.
- `mp_SmuMp1_SmnDec` defines MP1 SMN offsets:
  - `regMP1_SMN_C2PMSG_0` through `regMP1_SMN_C2PMSG_175`, offset range `0x0040` through `0x00ef`, all with base index `2`.
  - Interrupt/control/status helpers: `regMP1_SMN_IH_CREDIT`, `regMP1_SMN_IH_SW_INT`, `regMP1_SMN_IH_SW_INT_CTRL`, `regMP1_SMN_FPS_CNT`, and `regMP1_SMN_PUB_CTRL`.
  - External scratch registers: `regMP1_SMN_EXT_SCRATCH0` through `regMP1_SMN_EXT_SCRATCH31`, offset range `0x01c0` through `0x01df`.
- `mp_SmuMpASP_SmnDec` defines MPASP SMN offsets:
  - `regMPASP_SMN_C2PMSG_0` through `regMPASP_SMN_C2PMSG_175`, offset range `0x0040` through `0x00ef`, all with base index `1`.
  - MPASP interrupt helpers: `regMPASP_SMN_IH_CREDIT`, `regMPASP_SMN_IH_SW_INT`, and `regMPASP_SMN_IH_SW_INT_CTRL`.
- Public firmware-flag offsets include:
  - CRU0 aliases at `0xbeb009` with base index `3`: `regMPRAS_CRU0_MPRAS_FIRMWARE_FLAGS`, `regMPIFOE_CRU0_MPIFOE_FIRMWARE_FLAGS`, `regMP1_CRU0_MP1_FIRMWARE_FLAGS`, and `regMPIO_CRU0_MPIO_FIRMWARE_FLAGS`.
  - CRU1/MMIO-public aliases at `0x4009` with separate base indices: MPRAS `9`, MPIFOE `26`, MP1 `6`, and MPIO `23`.

## Control Flow

There is no runtime control flow. The preprocessor exposes constants when the header is included. Runtime behavior is determined by downstream driver code that combines these offsets with register access macros and the corresponding shift/mask definitions from `mp_15_0_8_sh_mask.h`.

The structural flow of the file is block-oriented: MP1 SMN definitions first, MPASP SMN definitions second, then public firmware-flag registers grouped by address block.

## Dependencies

This header has no `#include` dependencies and depends only on the C preprocessor. It implicitly depends on AMDGPU register-access conventions that interpret `reg...` names and `_BASE_IDX` values. The companion dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_8_sh_mask.h`, which defines the bit fields for many of the offsets declared here.

## Integration Points

AMDGPU power-management, SMU, interrupt, and firmware-communication code can include this header to address MP1/MPASP mailboxes and control registers on MP 15.0.8 ASICs. The dense `C2PMSG` ranges are the main host-to-processor communication surface. `IH_*` registers connect the management processor to interrupt handling. `EXT_SCRATCH*` registers provide general scratch/status storage. The public firmware-flag registers expose firmware interrupt-enable state across several MP public blocks.

Because these are raw hardware offsets, integration code must choose the matching ASIC-generation header. Mixing this file with a different generation's shift/mask header or accessor base table can silently target the wrong register.

## Risks

- Generated constants are brittle: a single wrong offset or `_BASE_IDX` can redirect hardware reads/writes to an unrelated register aperture.
- MP1 and MPASP contain many identically numbered `C2PMSG` registers at the same offsets but different base indices; using the wrong prefix can access the wrong management-processor block.
- CRU0 firmware-flag registers share the same literal offset and base index across several named blocks, while CRU1 aliases share offset `0x4009` but use different base indices. Manual edits could easily collapse distinct access paths.
- The file does not encode access width, read/write permissions, ordering constraints, or mailbox protocol semantics; those must come from the consuming driver logic.

## Test/Build Signals

- Build signal: any consumer that includes this header should compile without undefined `regMP1_*`, `regMPASP_*`, or firmware-flag offset macros for MP 15.0.8 paths.
- Preprocessor signal: every usable offset macro should retain its paired `_BASE_IDX` macro.
- Integration signal: register-access code should include the matching `mp_15_0_8_sh_mask.h` when it needs field extraction or updates.
- Runtime signal: mailbox and interrupt flows using these offsets should complete SMU/MP handshakes without timeouts, invalid responses, or interrupt-ack mismatches.

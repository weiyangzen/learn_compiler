# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/umc_v12_0.h

## Purpose
This header defines UMC 12.0 constants, address-bit mappings, MCA IPID decoding helpers, error classification prototypes, and the exported `umc_v12_0_ras` object used by AMDGPU RAS integration.

## Important APIs/Data Structures
- Register-layout constants include `UMC_V12_0_NODE_DIST`, `UMC_V12_0_INST_DIST`, per-channel offset, and cross-node offset.
- Counter constants define CE counter maximum, interrupt threshold, and initial value.
- Topology macros define channel and UMC instance counts plus total channel count.
- Address-expansion constants define normal-address to physical-address fanout and PA bit positions for columns, rows, channels, and banks.
- `MCA_IPID_2_*` macros decode die, channel, UMC instance, and socket IDs from MCA IPID fields.
- `check_error_type_func` is the callback signature used by status classification helpers.
- `umc_v12_0_ras` is declared for GMC/RAS setup code.

## Control Flow
The header has no runtime control flow. It supplies constants and macros consumed by the implementation to compute register offsets, classify MCA status, decode IPIDs, and expand bad-page retirement candidates.

## Dependencies
It includes `soc15_common.h` and `amdgpu.h` for SOC register helpers, `REG_GET_FIELD`, and AMDGPU device/type definitions. The IPID macros depend on `MCMP1_IPIDT0` field names provided by generated register headers included by users.

## Integration Points
`umc_v12_0.c` is the primary consumer. RAS and GMC code use the exported `umc_v12_0_ras` declaration to install the UMC 12.0 RAS backend. MCA paths can use the IPID decoding macros to associate raw banks with socket, die, UMC instance, and channel IDs.

## Risks
- Hard-coded bit positions encode hardware address mappings; wrong values cause bad-page retirement to reserve incorrect pages.
- `UMC_V12_0_TOTAL_CHANNEL_NUM(adev)` depends on `adev->gmc.num_umc`, so callers must initialize GMC topology first.
- IPID decoding assumes the UMC 12.0 IPID field layout and is not portable to other MCA formats.

## Test/Build Signals
- Build signal: including this header with UMC 12.0 generated register definitions should compile without undefined field macros.
- Runtime signal: decoded MCA IPIDs should match logged socket/die/channel topology.
- RAS signal: bad-page fanout should equal `UMC_V12_0_BAD_PAGE_NUM_PER_CHANNEL` where full row expansion is expected.

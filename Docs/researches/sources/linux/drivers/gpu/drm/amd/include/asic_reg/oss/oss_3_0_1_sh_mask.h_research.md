# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_sh_mask.h

## Purpose

`oss_3_0_1_sh_mask.h` is a generated AMD GPU register field header for the OSS 3.0.1 hardware block. It gives C preprocessor constants for bit masks and bit shifts inside OSS-related registers, covering interrupt handling, semaphore/virtualization controls, SRBM status and clocking, SDMA engines, and HDP/XDP host-data-path registers. The file contains no executable code; it is a hardware contract used by driver code to pack, unpack, and modify register values consistently.

## Important APIs/Data Structures

The public interface is the macro namespace. Each field is represented as paired constants:

- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for the field.
- `<REGISTER>__<FIELD>__SHIFT` gives the number of low bits to shift when encoding or decoding the field.

Major register families include:

- `IH_*` fields for VMID-to-PASID lookup, interrupt ring buffer control, read/write pointers, overflow state, interrupt enablement, level status, performance counters, DSM match controls, virtualization, and incomplete interrupt tracking.
- `SEM_*` fields for memory-client credits, performance counters, VF/PF reset state, mailbox registers, and semaphore status.
- `SRBM_*` fields for graphics selection, read control, status, soft reset, debug, clock gating, interrupts, firewall reporting, domain addressing, virtualization, and performance counters.
- `SDMA_CONFIG`, `SDMA0_*`, and `SDMA1_*` fields for SDMA clock gating, ring buffers, indirect buffers, doorbells, VM context, virtual addressing, preemption, mid-command state, write-back, and performance controls.
- `HDP_*` and `HDP_XDP_*` fields for host path control, nonsurface access, flush/write-combine behavior, P2P BARs, debug/status registers, and address high bits.

There are no structs, enums, functions, or inline helpers in this file.

## Control Flow

There is no runtime control flow. Compilation flow is limited to a conventional include guard:

1. `OSS_3_0_1_SH_MASK_H` prevents duplicate inclusion.
2. Macro definitions expose field masks and shifts.
3. The closing `#endif` terminates the guarded region.

At runtime, control flow is supplied by the AMDGPU driver call sites that include this header and combine these masks with register offsets from a matching address header.

## Dependencies

This header has no `#include` dependencies and does not depend on local types. Its practical dependency is semantic rather than syntactic: users must pair these field definitions with the corresponding OSS register address definitions, usually an `oss_3_0_1_d.h`/related address header or a compatible OSS 3.x address map. The mask names must match register names used by MMIO accessor macros elsewhere in the AMDGPU driver.

## Integration Points

The file integrates with AMDGPU register access code that reads and writes OSS MMIO registers. Typical consumers use these macros with helper patterns such as field extraction, read-modify-write, and field insertion, for example setting an `IH_RB_CNTL` enable bit or decoding `SDMA0_STATUS` state. It is also part of the generated ASIC register include tree under `drivers/gpu/drm/amd/include/asic_reg/oss`, alongside offset/address headers and enum headers for adjacent OSS revisions.

The main hardware integration areas are:

- Interrupt handling through `IH_*` ring-buffer and status fields.
- GPU virtualization through `VF`, `PF`, `VMID`, `PASID`, and virtual reset fields in `IH`, `SEM`, and `SRBM` registers.
- DMA scheduling and command processing through duplicated `SDMA0_*` and `SDMA1_*` field layouts.
- Host path/cache/flush behavior through `HDP_*` and `HDP_XDP_*` fields.

## Risks

Because the constants encode hardware layout, small edits can cause silent hardware misprogramming. Risk is highest around duplicate-looking SDMA0/SDMA1 definitions, W1C/sticky status fields, overflow-clear fields, address fields with nonzero shifts, and virtualization fields that affect PF/VF isolation. Another risk is revision skew: this is OSS 3.0.1, while nearby files cover OSS 3.0 and other versions; pairing this file with the wrong offset or enum revision can compile cleanly but address incompatible bitfields. Some names contain reserved fields or unusual generated names, so manual cleanup would be more dangerous than leaving generator output intact.

## Test/Build Signals

Useful validation signals are compile-time rather than unit-test oriented:

- The header should compile when included by AMDGPU code with `CONFIG_DRM_AMDGPU` paths enabled.
- Macro references in driver code should resolve without redefinition or missing-symbol warnings.
- Static checks should preserve the exact mask/shift spelling expected by existing register helper macros.
- Hardware-facing smoke tests would be GPU initialization, interrupt ring setup, SDMA ring startup, reset handling, and suspend/resume on ASICs that use OSS 3.0.1-compatible definitions.
- A lightweight local signal for this research work is confirming the file is a macro-only guarded header with no includes, functions, or checklist edits.

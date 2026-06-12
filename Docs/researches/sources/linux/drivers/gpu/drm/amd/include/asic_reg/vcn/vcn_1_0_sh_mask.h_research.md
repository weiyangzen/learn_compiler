# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_1_0_sh_mask.h

## Purpose
This generated AMDGPU register header defines bitfield shift and mask constants for VCN 1.0/UVD hardware registers. It does not define register addresses itself; it supplies the per-field extraction and composition metadata that driver code uses after selecting an MMIO register from the companion offset headers.

The covered hardware surface spans VCN power gating, dynamic power gating, JPEG decode/ring control, semaphore commands, VCPU and system command mailboxes, clock-gating controls, memory-interface registers, ring buffer registers, reset/status registers, context IDs, and timeout controls.

## Important APIs/Data Structures
- Include guard: `_vcn_1_0_SH_MASK_HEADER`.
- Macro naming convention: `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field, and `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask used to isolate or insert that field.
- Full-width data fields: scratch, GPCOM data, BAR low/high, context, and rptr-address fields use `0xFFFFFFFFL` masks where the register payload is the full 32-bit value.
- Address and ring fields: base, size, read-pointer, and write-pointer fields generally encode alignment in the shift/mask, for example JPEG ring pointers shift by 4 and JPEG ring base shifts by 6.
- Repeated address configuration fields: `*_ADDR_CONFIG` families share the same topology fields for pipes, interleave size, banks, shader engines, GPUs, row size, lower-pipe selection, and SE enable.
- Power and clock fields: `UVD_PGFSM_CONFIG`, `UVD_PGFSM_STATUS`, `UVD_POWER_STATUS`, `UVD_SUVD_CGC_GATE`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_CTRL`, `UVD_CGC_*`, and `JPEG_CGC_*` describe power-state and clock-gating control/status bits.
- Control/status families: `UVD_ENGINE_CNTL`, `UVD_SOFT_RESET`, `UVD_STATUS`, `UVD_VCPU_CNTL`, `UVD_JRBC_STATUS`, and semaphore timeout registers expose the bits that sequence engine startup, reset, busy/ack reporting, VCPU operation, and timeout handling.

## Control Flow
There is no executable control flow in this header. The practical flow is imposed by consuming driver code:

1. Select an MMIO register address from a matching offset header.
2. Build a register value by shifting logical field values with `__SHIFT` and masking with `_MASK`.
3. Write the register through the AMDGPU register access helpers.
4. Read status registers and decode fields by masking and shifting back to zero-based values.

The layout of this file follows hardware address blocks rather than software call order. It starts with `uvd_uvd_pg_dec` power-gating fields, moves through general decode/JPEG fields, and ends with `uvd_uvddec` fields for semaphores, JRBC/RBC rings, LMI/VCPU registers, resets, status, and context tracking.

## Dependencies
- Depends only on the C preprocessor; it introduces no types, functions, inline code, or external includes.
- Its macro names are meaningful only when paired with VCN/UVD register offset definitions and AMDGPU register read/write helpers in the wider driver.
- The constants reflect AMD hardware register specifications, so semantic correctness depends on the generated source data rather than local C logic.
- Several families correspond to VCN 1.0-era naming that still uses `UVD_*` prefixes for decode/video blocks.

## Integration Points
- Included by VCN 1.0 AMDGPU driver code that needs field-level access to power, reset, JPEG, VCPU, LMI, semaphore, clock-gating, and ring-buffer registers.
- Integrates with offset headers that define `mm...` register identifiers; this file supplies the bitfield part of a register access while the offset header supplies the address/index part.
- Integrates with firmware/bootstrap paths through VCPU cache BAR, cache offset/size, GPCOM command/data, scratch, and engine-control fields.
- Integrates with scheduling and command submission through RBC/JRBC ring base, size, read/write pointer, poll, prefetch, and no-fetch/no-update fields.
- Integrates with power management through PGFSM, power-status, dynamic power gating pause/LMA, CGC gate/status/control, and soft-reset fields.

## Risks
- Field masks are already shifted into register position; treating them as unshifted widths would produce invalid values.
- Many fields encode alignment by omitting low address bits. Passing byte addresses or sizes without applying the documented shift/mask pattern can silently truncate low bits.
- The file is generated hardware data. Hand edits can desynchronize the driver from the ASIC specification and are difficult to validate by inspection.
- Similar register families repeat with small suffix differences, such as `RB`, `RB2`, `RB3`, `RB4`, `JRBC`, and JPEG rings. Copying the wrong macro family can target a different hardware queue.
- Power, reset, and clock-gating bits may have ordering requirements in consuming code even though this header cannot express those requirements.
- Some full-width masks use an `L` suffix; consumers should avoid assumptions about signedness and width beyond the established AMDGPU macro style.

## Test/Build Signals
- A normal kernel build that includes AMDGPU VCN 1.0 paths is the primary compile signal; broken macro names or malformed constants will surface as preprocessor or compile failures.
- Runtime validation requires hardware or emulation capable of exercising VCN 1.0 power, reset, JPEG, ring, and firmware paths.
- Useful driver-level signals include successful VCN firmware load, ring tests, JPEG decode tests, power-management transitions, suspend/resume, and absence of GPU reset or timeout messages.
- Since this file contains only constants, there is no standalone unit test target; regressions usually appear when a consuming source writes an invalid register value or waits forever on a status bit.

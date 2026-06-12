# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_agu_cout1_master_regs.h

## Purpose
This header provides the five ROI base-offset register addresses for the `cout1_master` AGU lane inside the low MME control descriptor space. It is an auto-generated leaf header for a single `MME_AGU_CORE` instance, so its job is narrow: give driver code stable symbolic names for the per-dimension offsets that steer how this lane walks tensor memory.

## Important APIs/Data Structures
Important symbols are the five contiguous `mm...ROI_BASE_OFFSET_<n>` register macros, covering indices 0 through 4 at addresses 0x40CB254 through 0x40CB264. The data model is a five-entry offset vector rather than a C struct; callers build higher-level descriptors by writing these macros alongside tensor/base-address headers such as `dcore0_mme_ctrl_lo_arch_tensor_a_regs.h`, `dcore0_mme_ctrl_lo_arch_tensor_b_regs.h`, or `dcore0_mme_ctrl_lo_arch_tensor_cout_regs.h` depending on whether the lane feeds input or output traffic.

## Control Flow
There is no executable control flow in the file itself. The implied programming flow is descriptor assembly: software chooses base addresses, writes tensor shape/stride metadata, then fills these ROI offsets for the specific `cout1_master` lane before the top-level MME control block is kicked via `dcore0_mme_ctrl_lo_regs.h`.

## Dependencies
The header has no includes beyond its guard and depends only on the generated naming/address convention. Its real dependency is semantic: other code must already know which descriptor slot and lane role this register window belongs to.

## Integration Points
Integration is with the broader low-level MME descriptor set. The closest listed peers are `dcore0_mme_ctrl_lo_arch_base_addr_regs.h`, `dcore0_mme_ctrl_lo_arch_non_tensor_start_regs.h`, `dcore0_mme_ctrl_lo_arch_non_tensor_end_regs.h`, `dcore0_mme_ctrl_lo_arch_tensor_a_regs.h`. The lane naming indicates pairing between master/slave execution sides and between `in*` or `cout*` logical streams.

## Risks
The main risk is programming the wrong lane or mixing master/slave variants, because every file has the same five-register shape and only the name/address window changes. Another risk is silent dimensional mismatch if software assumes fewer or more ROI offsets than the five exposed entries.

## Test/Build Signals
Build signal is minimal: successful compilation proves the macro names are present. Runtime confidence usually comes from descriptor programming paths that can read/write this contiguous address slice and from bring-up traces showing the expected AGU lane consumes five ROI offsets without address overlap.


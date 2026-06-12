# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_hw_utils.c

## Purpose
Implements common low-level hardware utility helpers for Atlantic MMIO register access, bitfield updates, descriptor-cache invalidation, error conversion, and traffic-class queue math.

## Important APIs/Data Structures
Public functions include `aq_hw_write_reg_bit`, `aq_hw_read_reg_bit`, `aq_hw_read_reg`, `aq_hw_write_reg`, `aq_hw_read_reg64`, `aq_hw_write_reg64`, `aq_hw_invalidate_descriptor_cache`, `aq_hw_err_from_flags`, `aq_hw_num_tcs`, and `aq_hw_q_per_tc`. They operate on `struct aq_hw_s` and its config/capability fields.

## Control Flow
Register read helpers perform MMIO reads and detect possible device unplug by checking both the target read and `hw_alive_check_addr` for all-ones values, setting `AQ_HW_FLAG_ERR_UNPLUG`. Bit writes read-modify-write masked fields. 64-bit helpers choose native `readq/writeq` or lo/hi non-atomic access depending on `op64bit`. Descriptor-cache invalidation toggles a hardware low-level helper, checks error flags, and polls for completion. TC helpers map configured TC mode to number of TCs or queues per TC.

## Dependencies
Depends on Linux MMIO APIs, non-atomic 64-bit IO helpers, `aq_hw.h`, `aq_nic.h`, `aq_utils` flag helpers, and `hw_atl_llh` low-level descriptor-cache functions.

## Integration Points
Used broadly by hardware generation code and higher-level paths that need safe register access or error status. `aq_hw_err_from_flags` normalizes hardware flags into errno values for callers.

## Risks
All-ones register reads can be legitimate only if the alive check also fails; false positives mark unplug. Poll timeout result in descriptor invalidation is not explicitly assigned to `err` after polling, so callers rely mainly on pre-poll flag errors. TC queue math assumes fixed hardware layouts.

## Test/Build Signals
Build validates hardware helper symbols. Runtime signals include proper unplug/error propagation, successful descriptor-cache invalidation, correct 64-bit counter reads on op64 and lo/hi devices, and expected queue distribution for 1/4/8 TC modes.

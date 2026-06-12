# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_startstop.c

## Purpose
`pvr_fw_startstop.c` contains the low-level register sequence for starting and stopping the GPU firmware processor and surrounding hardware blocks. It handles soft reset, SLC setup, AXI-ACE configuration, BIF catalog programming, processor wrapper initialization, boot release, idle polling, and reset assertion on shutdown.

## Important APIs/data structures
The exported APIs are `pvr_fw_start()` and `pvr_fw_stop()`. Internal helpers initialize AXI-ACE, BIF catalog bases, and SLC miscellaneous control. The file relies heavily on feature and quirk gates such as `xe_tpu2`, `pbe2_in_xe`, `sys_bus_secure_reset`, `layout_mars`, `xt_top_infrastructure`, and `gpu_multicore_support`.

## Control flow
Start optionally disables secure bus protection, resets RISC-V FWCORE boot, asserts soft reset, releases Rascal/Dust and then most blocks except the firmware processor, initializes SLC, calls the processor-specific wrapper init, configures AXI-ACE and BIF for non-MIPS processors, waits required cycles, releases firmware reset, and boots RISC-V firmware if applicable. Stop polls sidekick/SLC/BIF/PM/SLC status until idle, clears MTS DM associations, handles META debugger halt state, checks Garten or MARS idle depending on hardware layout, and reasserts soft reset.

## Dependencies
The file depends on firmware core state for processor type and wrapper ops, `pvr_vm` for kernel page-catalog DMA address, META register access for debugger checks, Rogue CR definitions, and feature/quirk query helpers.

## Integration points
`pvr_fw_init()` calls `pvr_fw_start()` before waiting for firmware boot. Error paths and finalization call `pvr_fw_stop()` to quiesce the processor. Processor-specific files supply the wrapper init callback invoked during start.

## Risks
Register ordering and read-back fences are critical; removing reads or delays can leave SOCIF pipelines or firmware reset sequencing unstable. Stop behavior varies for META vs RISC-V/MIPS and MARS vs non-MARS layouts; feature detection errors can cause idle polls to wait on bits that never assert. `pvr_fw_start()` calls `wrapper_init()` without checking its return value, so current wrapper failures may not abort startup unless the wrapper itself leaves later boot checks failing.

## Test/build signals
Build signals include complete Rogue CR macro coverage across supported cores. Runtime signals include successful firmware boot after start, no poll timeouts during stop, correct behavior on RISC-V FWCORE boot sequencing, and no idle polling failures on MARS and non-MARS hardware variants.

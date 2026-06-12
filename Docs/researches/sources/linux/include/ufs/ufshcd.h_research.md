# Research: sources/linux/include/ufs/ufshcd.h

## Purpose
This is the main UFS host controller driver header. It declares host state, request tracking, query/device-command structures, power/clock management, variant hooks, capabilities/quirks, MCQ support, helpers, and exported UFS core APIs.

## Important APIs/Data Structures
Important structs include `uic_command`, `ufshcd_lrb`, `ufs_query`, `ufs_dev_cmd`, `ufs_clk_info`, `ufs_pa_layer_attr`, `ufs_pwr_mode_info`, TX equalization records, `ufs_hba_variant_ops`, `ufs_clk_gating`, `ufs_clk_scaling`, `ufs_stats`, `ufs_hba_variant_params`, `ufs_hba_monitor`, `ufshcd_mcq_opr_info_t`, `ufs_hba`, and `ufs_hw_queue`. It also defines UFS host state, PM levels, quirks, capabilities, link-state helpers, register access macros, DME wrappers, and many exported functions such as `ufshcd_init()`, `ufshcd_remove()`, `ufshcd_send_uic_cmd()`, and `ufshcd_change_power_mode()`.

## Control Flow
Platform drivers allocate and initialize `ufs_hba`, call core init, configure variant hooks, enable the HBA, create SCSI hosts/queues, issue UIC/DME/link commands, handle interrupts and errors, and coordinate suspend/resume, clock gating/scaling, WriteBooster, MCQ, and recovery.

## Dependencies
It depends on block, SCSI, devfreq, PM runtime, MSI, debugfs, crypto, and UFS protocol/register headers: `unipro.h`, `ufs.h`, `ufs_quirks.h`, and `ufshci.h`.

## Integration Points
It is the shared contract between UFS core code and platform-specific host drivers. Variant ops customize setup, power changes, regulator events, link startup, debug, and MCQ behavior.

## Risks
`ufs_hba` is central shared state with concurrency across SCSI, interrupt, PM, error handler, and devfreq paths. Capability and quirk bits must gate hardware features carefully. MCQ offsets and queue state are register-layout sensitive.

## Test/Build Signals
Signals include UFS platform driver builds, successful probe/scan, SCSI I/O under load, suspend/resume, hibern8, error recovery, WriteBooster toggles, MCQ queue operation, and lockdep/KASAN-clean runs.

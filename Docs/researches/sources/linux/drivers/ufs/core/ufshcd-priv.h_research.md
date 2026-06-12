# Research: sources/linux/drivers/ufs/core/ufshcd-priv.h

## Purpose
`ufshcd-priv.h` is the private UFS core interface header. It declares internal core helpers, optional feature hooks, variant-operation wrappers, runtime PM wrappers, unit/LUN helpers, MCQ queue helpers, exception-event mask helpers, TX EQ APIs, and RPMB hooks.

## Important APIs/Data Structures
- Query and descriptor APIs: `ufshcd_query_descriptor_retry()`, `ufshcd_read_desc_param()`, `ufshcd_query_attr*()`, `ufshcd_query_flag()`, and `ufshcd_read_string_desc()`.
- MCQ APIs and inline queue helpers: `ufshcd_mcq_init()`, `ufshcd_mcq_sq_cleanup()`, `ufshcd_mcq_abort()`, `ufshcd_tag_to_cmd()`, `ufshcd_inc_sq_tail()`, CQ head/tail helpers, and `ufshcd_mcq_cur_cqe()`.
- Variant wrappers: clock, link, power, suspend/resume, device reset, MCQ resource, ESI, RX FOM, TX EQTR, and quirk callbacks.
- Optional feature wrappers: hwmon stubs, RPMB stubs, and TX EQ function declarations.
- Runtime PM wrappers target `hba->ufs_device_wlun->sdev_gendev`.

## Control Flow
Most functions are declarations implemented elsewhere. Inline wrappers check for `hba->vops` and callback availability before invoking variant operations, returning neutral defaults or `-EOPNOTSUPP` where absence is meaningful. Queue helpers read/write MCQ MMIO registers and update cached queue slots.

## Dependencies
Depends on Linux runtime PM, UFS public headers, SCSI/blk-mq types through included headers, UFSHCI registers, UFS HBA fields, and optional config symbols such as `CONFIG_SCSI_UFS_HWMON` and `CONFIG_RPMB`.

## Integration Points
This header is included throughout `drivers/ufs/core` and host drivers. It defines the private contract between `ufshcd.o`, sysfs/debugfs, MCQ, TX EQ, crypto, BSG, hwmon, RPMB, and vendor variant operations.

## Risks
Because it centralizes many private interfaces, signature changes have broad blast radius. Default return values in variant wrappers are semantically important: some absent hooks are success, others unsupported. Inline MMIO queue helpers must be used with the documented locks and valid queue initialization.

## Test/Build Signals
Full UFS builds with optional features enabled/disabled exercise this header. Link errors reveal declaration/implementation drift; runtime MCQ tests validate queue helper math; suspend/resume and power-mode tests validate variant wrapper defaults and PM wrapper targets.

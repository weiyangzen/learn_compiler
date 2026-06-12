# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pm_dbgfs_utils.h

## Purpose
Defines the row-description format and macros used to map firmware/admin PM info struct members into printable debugfs table entries.

## Important APIs/Data Structures
`struct pm_status_row`, macros `PM_INFO_MEMBER_OFF`, `PM_INFO_REGSET_ENTRY_MASK`, `PM_INFO_REGSET_ENTRY32`, and the two formatting function declarations.

## Control Flow
Header-only compile-time offset construction for PM status tables.

## Dependencies
Depends on `icp_qat_fw_init_admin.h` for the PM info struct layout and standard Linux types/macros.

## Integration Points
Used by PM-specific debugfs printers to define lookup tables concisely.

## Risks
Offset macros assume the admin PM info struct layout is stable. A field rename/reorder would invalidate tables silently.

## Test/Build Signals
Build success and correctly printed PM fields are the validation signals.

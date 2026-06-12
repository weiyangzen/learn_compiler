# Research: sources/linux/drivers/virt/coco/guest/Kconfig

## Purpose
Defines shared Trusted Security Module guest infrastructure symbols for configfs reports and measurement registers.

## Important APIs/Data Structures
`TSM_GUEST` is a hidden umbrella bool. `TSM_REPORTS` is a tristate that selects `TSM_GUEST` and `CONFIGFS_FS`. `TSM_MEASUREMENTS` is a bool that selects `TSM_GUEST` and `CRYPTO_HASH_INFO`.

## Control Flow
Provider drivers select `TSM_REPORTS` and/or `TSM_MEASUREMENTS`. These selections cause the shared guest Makefile to build `report.o` as `tsm_report.o` and/or `tsm-mr.o`.

## Dependencies
Depends on configfs for report item creation and crypto hash-name metadata for measurement-register attribute naming.

## Integration Points
SEV, TDX, and Arm CCA use `TSM_REPORTS`; TDX also uses `TSM_MEASUREMENTS`. The top-level CoCo Makefile enters this directory when `CONFIG_TSM_GUEST` is selected.

## Risks
`TSM_REPORTS` being tristate while `TSM_MEASUREMENTS` is bool can create different linkage expectations for providers. Consumers must select the right shared feature or exported helper symbols will not be present.

## Test/Build Signals
Configuration checks should confirm selecting provider drivers pulls in configfs or hash metadata as expected. Build tests should cover reports-only, measurements-only, and combined TSM guest support.

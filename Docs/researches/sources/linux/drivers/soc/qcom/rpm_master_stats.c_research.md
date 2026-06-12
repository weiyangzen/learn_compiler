# Research: sources/linux/drivers/soc/qcom/rpm_master_stats.c

## Purpose
`rpm_master_stats.c` exposes Qualcomm RPM master sleep/bringup statistics through debugfs. It maps one or more RPM message RAM slices from phandles and creates one debugfs file per master name.

## Important APIs/Data Structures
`struct master_stats_data` stores an MMIO base pointer and label for one debugfs file. `struct rpm_master_stats` is a packed firmware layout containing active core masks, shutdown and bringup timestamps, wakeup reason, transition durations, and XO shutdown counters. `master_stats_show()` copies the structure from MMIO and formats it for seq_file output.

## Control Flow
Probe counts strings in `"qcom,master-names"`, allocates an array of `master_stats_data`, creates the `qcom_rpm_master_stats` debugfs root, and loops over each index. For each entry it parses the matching `"qcom,rpm-msg-ram"` phandle, resolves the resource, maps it with `devm_ioremap()`, reads the corresponding master label, and creates a read-only debugfs file. Remove deletes the debugfs tree.

## Dependencies
The file depends on debugfs/seq_file, platform devices, OF phandle and address parsing, MMIO, and module infrastructure. It is standalone relative to the other listed files.

## Integration Points
The OF compatible is `"qcom,rpm-master-stats"`, but the file intentionally omits `MODULE_DEVICE_TABLE` because it is a debugging module intended for manual loading. Device-tree supplies parallel arrays of RPM message RAM phandles and human-readable master names. Users read debugfs files to inspect the current firmware-maintained statistics.

## Risks
The driver’s only purpose is debugfs exposure, so it treats debugfs file creation failures as probe failures. The code assumes `"qcom,master-names"` count matches available `"qcom,rpm-msg-ram"` phandles; missing phandles or labels abort probe after removing debugfs. It copies a fixed packed layout from firmware memory, so layout drift would produce misleading values. No synchronization with firmware updates is performed while copying.

## Test/Build Signals
The file registers with `module_platform_driver(master_stats_driver)`, sets PM not required on successful probe, and removes debugfs recursively. Build coverage requires debugfs and OF address helpers. Runtime validation is the presence of `debugfs/qcom_rpm_master_stats/<master>` files and plausible timestamp/counter output. There is no automated test in the file.

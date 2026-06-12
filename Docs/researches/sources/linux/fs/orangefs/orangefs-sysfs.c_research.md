# Research: sources/linux/fs/orangefs/orangefs-sysfs.c

## Purpose
This file implements OrangeFS sysfs controls and counters under `/sys/fs/orangefs`. It exposes local kernel tunables, daemon-backed cache/performance parameters, readahead settings, performance counters, and read/write statistics.

## Important APIs and Data Structures
Public functions are `orangefs_sysfs_init()` and `orangefs_sysfs_exit()`. The central wrapper is `struct orangefs_attribute`, dispatched through `orangefs_sysfs_ops`. Important helpers include `sysfs_int_show()`, `sysfs_int_store()`, `sysfs_service_op_show()`, and `sysfs_service_op_store()`. Kobjects are created for `orangefs`, `acache`, `capcache`, `ccache`, `ncache`, `perf_counters`, and `stats`.

## Control Flow
Generic sysfs show/store dispatch converts `struct attribute` to `struct orangefs_attribute`. Local integer attributes read and write kernel globals such as operation, slot, cache, dcache, and getattr timeouts. Daemon-backed show operations allocate either `ORANGEFS_VFS_OP_PARAM` or `ORANGEFS_VFS_OP_PERF_COUNT`, check daemon liveness, map kobject/name pairs to parameter or performance-counter operations, call `service_operation()`, and format returned values. Store operations parse and validate user input, map it to a parameter set operation, and send it to the daemon. Initialization allocates and registers all kobjects in a parent/child hierarchy and sends uevents; failure paths put already-created kobjects. Exit puts all kobjects.

## Dependencies
The file depends on sysfs/kobject APIs, OrangeFS operation allocation/service, daemon liveness checks, feature flags, parameter and performance request constants, timeout globals, and `orangefs_stats`.

## Integration Points
`orangefs-mod.c` initializes and exits sysfs. File operations increment `orangefs_stats` read/write counters displayed under `stats`. Readahead sysfs attributes are gated by `orangefs_features`. Daemon-backed settings interact with the userspace client through the request-device service path.

## Risks
Many attributes are string-dispatched by kobject and attribute names, so renames must update all branches. Daemon-backed sysfs operations fail when the client is not running. Store validation sometimes maps invalid values to `-EINVAL` through intermediate zero return codes. Kobject cleanup relies on release callbacks freeing global object pointers and can be sensitive to partial initialization failures.

## Test and Build Signals
Build requires sysfs and OrangeFS parameter constants. Runtime tests should cover reading/writing local timeout attributes, reading stats counters after file I/O, daemon-backed cache parameter get/set, performance counter reads, feature-gated readahead attributes, invalid value rejection, daemon-not-running behavior, and clean sysfs teardown.

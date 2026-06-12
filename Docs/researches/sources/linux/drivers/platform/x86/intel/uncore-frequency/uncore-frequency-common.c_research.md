# Research: sources/linux/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.c

## Purpose
Provides shared sysfs object management for Intel uncore frequency limit controls across backend implementations.

## Important APIs/Data Structures
Global callbacks `uncore_read` and `uncore_write` are installed by `uncore_freq_common_init()`. `struct uncore_data` instances carry package/domain/fabric-cluster metadata, valid control fields, kobject state, and attribute storage. Exported helpers include `uncore_freq_common_init()`, `uncore_freq_common_exit()`, `uncore_freq_add_entry()`, and `uncore_freq_remove_die_entry()`.

## Control Flow
Common init creates the root kobject and stores backend callbacks. Adding an entry allocates an ida instance id, creates a domain kobject, builds read/write attributes based on valid masks, and increments instance count. Sysfs show/store handlers delegate to backend callbacks for min/max/current/initial frequency and render read-only metadata. Removal deletes attribute groups, kobjects, and ids. Common exit removes the root when all instances are gone.

## Dependencies
Uses kobjects/sysfs, ida allocation, mutexes, backend callback function pointers, and `uncore-frequency-common.h` data definitions.

## Integration Points
Backend drivers call into this file after discovering an uncore frequency domain. User space controls frequency limits through generated sysfs files under the Intel uncore root.

## Risks
Attribute creation depends on backend-provided valid masks and metadata; bad masks expose wrong files. Store handlers parse user input and rely on backend writes for range enforcement. Root removal must match instance accounting.

## Test/Build Signals
Runtime signals include root/domain sysfs directory creation, readable metadata files, writable min/max frequency controls where valid, and clean removal. Build verifies backend callback signatures.

# Research: sources/linux/tools/perf/arch/s390/util/machine.c

## Purpose
- Adjusts s390 kernel module text start and size using sysfs section addresses.

## Important APIs/Data Structures
- `arch__fix_module_text_start(u64 *start, u64 *size, const char *name)` is the architecture hook.
- The hook reads `module/<name>/sections/.text` from sysfs.

## Control Flow
- The function derives a module name from the bracketed module symbol name, attempts to read `.text`, and leaves the original start on failure.
- On success it subtracts the difference between module load address and text start from the module size.

## Dependencies
- Depends on sysfs module section files and perf symbol/machine hooks.
- Uses `PATH_MAX`, sysfs read helpers, and debug logging.

## Integration Points
- Called by generic machine/symbol loading when normalizing module text ranges on s390.
- Accounts for s390 module GOT data before the text segment.

## Risks
- The module-name slicing assumes names are bracketed in the expected form.
- If sysfs section files are unavailable, perf falls back to the unadjusted module start.

## Test/Build Signals
- Build signal is successful s390 machine utility compilation.
- Runtime signal is module text symbols resolving with corrected starts when sysfs provides `.text` addresses.

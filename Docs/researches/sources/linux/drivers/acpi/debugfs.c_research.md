# Research: sources/linux/drivers/acpi/debugfs.c

## Purpose
Creates the top-level ACPI debugfs directory so other ACPI components can publish debugfs content under a shared anchor.

## Important APIs/Data Structures
- `struct dentry *acpi_debugfs_dir`: exported global directory entry used by other files.
- `acpi_debugfs_init()`: init function that creates the `acpi` debugfs directory.

## Control Flow
`acpi_debugfs_init()` runs during ACPI core initialization and simply calls `debugfs_create_dir("acpi", NULL)`, storing the returned dentry in the exported global.

## Dependencies
- Debugfs core.
- ACPI initialization sequencing from the bus/core code that invokes `acpi_debugfs_init()`.
- `internal.h` for internal ACPI declarations.

## Integration Points
- Exported `acpi_debugfs_dir` is the integration surface; other ACPI drivers can create files beneath it.
- Called from the ACPI core init path after the main ACPI bus is up.

## Risks
- Minimal local logic; the main risk is consumers assuming the directory exists before `acpi_debugfs_init()` has run.
- Debugfs may be unavailable or disabled in some environments, so downstream debug publishers must tolerate a null/failed dentry path.

## Test/Build Signals
- Successful init is visible as `/sys/kernel/debug/acpi` when debugfs is mounted.
- There are no local logs or error checks in this file; failures would mostly surface in downstream debugfs users.

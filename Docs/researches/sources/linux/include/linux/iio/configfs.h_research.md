# Research: sources/linux/include/linux/iio/configfs.h

## Purpose
This header declares the IIO configfs subsystem object.

## Important APIs/Data Structures
The important declaration is `extern struct configfs_subsystem iio_configfs_subsys`.

## Control Flow
IIO configfs code registers and unregisters the exported subsystem object with configfs during subsystem setup and teardown.

## Dependencies
It relies on `struct configfs_subsystem` being visible to implementation files that include configfs definitions.

## Integration Points
IIO core configfs initialization and dynamically configurable IIO objects use this subsystem as their configfs root.

## Risks
Initialization and teardown ordering must match configfs object lifetimes. Include users must ensure the configfs subsystem type is declared before use.

## Test/Build Signals
Build IIO configfs support. Runtime signals include registration of the IIO configfs subsystem, directory creation/removal, and dynamic object lifecycle tests.

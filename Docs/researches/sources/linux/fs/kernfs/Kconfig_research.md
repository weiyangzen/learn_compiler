# Research: sources/linux/fs/kernfs/Kconfig

## Purpose
`Kconfig` declares the internal `KERNFS` configuration symbol. Kernfs is not user-selected directly here; it is intended to be selected by higher-level users such as sysfs or cgroup-style pseudo filesystems.

## Important APIs/Data Structures
The only symbol is `config KERNFS`, a boolean with `default n`. There are no runtime APIs or data structures in this file.

## Control Flow
There is no executable control flow. Kconfig dependency resolution enables or disables compilation of kernfs sources depending on whether another configuration option selects `KERNFS`.

## Dependencies
This file has no explicit `depends on` clause. Its effective dependencies are imposed by the subsystems that select it and by the source files compiled when it is enabled.

## Integration Points
The symbol gates the kernfs pseudo filesystem implementation built by the surrounding kernel build system. `Makefile` in the same directory lists the objects compiled when the directory is included.

## Risks
Because the symbol defaults to off and has no prompt, missing `select KERNFS` in a user subsystem would produce unresolved functionality or build omissions. Adding a prompt or defaults here would change the configuration model for kernfs users.

## Test/Build Signals
Build signals include configurations where sysfs/cgroup users select kernfs and the kernfs object list compiles, plus minimal configurations where `KERNFS=n` excludes the directory without prompting users.

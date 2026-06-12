# Research: sources/linux/fs/pstore/Makefile

## Purpose
The pstore Makefile maps Kconfig symbols to kernel objects and groups multi-file modules for the core filesystem/interface, RAM backend, zoned storage layer, and block backend.

## Important APIs/Data Structures
It defines `pstore-objs`, `ramoops-objs`, `pstore_zone-objs`, and `pstore_blk-objs`. Conditional object additions attach `ftrace.o` and `pmsg.o` to the core `pstore` object when the matching frontend symbols are enabled.

## Control Flow
When `CONFIG_PSTORE` is enabled, `pstore.o` is built from `inode.o` and `platform.o`, plus optional `ftrace.o` and `pmsg.o`. `CONFIG_PSTORE_RAM` builds `ramoops.o` from `ram.o` and `ram_core.o`. `CONFIG_PSTORE_ZONE` builds `pstore_zone.o` from `zone.o`, and `CONFIG_PSTORE_BLK` builds `pstore_blk.o` from `blk.o`.

## Dependencies
The Makefile depends entirely on the Kconfig symbols defined in the pstore Kconfig. Source-level dependencies are reflected in object grouping: core pstore code is needed before frontends can register, and pstore/blk depends on the zone object through Kconfig selection.

## Integration Points
The object grouping establishes link-time integration for internal declarations in `internal.h` and `ram_internal.h`. It also preserves module names noted in source metadata: `ramoops` remains the module for RAM-backed pstore, while block support builds as `pstore_blk`.

## Risks
Incorrect object grouping would produce missing symbols such as pstore frontend registration helpers, `persistent_ram_*` functions, or `register_pstore_zone()`. Optional frontend objects must remain tied to their Kconfig symbols because `internal.h` supplies stubs when they are absent.

## Test/Build Signals
Successful builds should produce `pstore.o` for core support, include `ftrace.o` or `pmsg.o` only when selected, and build `ramoops.o`, `pstore_zone.o`, and `pstore_blk.o` under their respective symbols.

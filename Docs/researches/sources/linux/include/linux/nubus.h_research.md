# Research: sources/linux/include/linux/nubus.h

## Purpose
`nubus.h` defines the Linux driver-facing interface for classic Apple NuBus hardware. It models NuBus boards, functional resources, ROM directory traversal, procfs presentation, and driver registration.

## Important APIs/Data Structures
- `struct nubus_dir` and `struct nubus_dirent` represent ROM directory traversal state and entries.
- `struct nubus_board` embeds a `struct device` and stores slot, board name, ROM format block, directory pointers, address, CRC, revision, format, lanes, and procfs entry.
- `struct nubus_rsrc` describes a functional resource and links it to a board.
- `struct nubus_driver` wraps a `device_driver` with board probe/remove callbacks.
- Directory APIs include `nubus_get_root_dir()`, `nubus_get_board_dir()`, `nubus_get_func_dir()`, `nubus_readdir()`, `nubus_find_rsrc()`, `nubus_rewinddir()`, `nubus_get_subdir()`, and resource memory/string helpers.
- Driver APIs include `nubus_device_register()`, `nubus_driver_register()`, and `nubus_driver_unregister()`.

## Control Flow
Platform NuBus discovery creates `nubus_board` objects, parses their ROM directories, and registers functional resources on `nubus_func_rsrcs`. Drivers iterate resources with `for_each_func_rsrc()` or `for_each_board_func_rsrc()`, inspect ROM entries, and bind through the driver model.

## Dependencies
The header depends on `linux/device.h`, architecture NuBus definitions from `asm/nubus.h`, and NuBus UAPI constants. Optional procfs helpers are compiled as real functions with `CONFIG_PROC_FS` or as stubs otherwise.

## Integration Points
NuBus bus discovery, legacy Macintosh device drivers, ROM resource parsing, and `/proc/bus/nubus` reporting use this interface. The inline `nubus_set_drvdata()` and matching getter integrate with the generic device driver-data API.

## Risks
ROM directory data is hardware-provided and uses unusual 24-bit fields, so parsers must validate lengths and offsets. Slot zero has special semantics and a bogus board name. Procfs support is conditional; drivers must not rely on proc entries when `CONFIG_PROC_FS` is disabled.

## Test/Build Signals
Build signals include successful compilation on NuBus-capable architectures with and without procfs. Runtime tests should enumerate boards/resources, read directory entries, retrieve resource strings/memory, and verify driver probe/remove behavior for matching boards.

# Research: sources/linux/tools/testing/selftests/ia64/aliasing-test.c

## Purpose

`aliasing-test.c` exercises `/dev/mem`, PCI legacy memory, PCI ROM, and `/proc/bus/pci` mmap/read cases that have historically caused IA-64 machine check or aliasing problems. The test treats expected unmappability as acceptable; the important failure mode is inability to access paths that should be safe or a system-level fault.

## Important APIs and Data Structures

- `map_mem(path, offset, length, touch)` opens a memory-like file, optionally issues `PCIIOC_MMAP_IS_MEM` for `/proc/bus/pci/*`, maps the requested range, optionally reads through it, unmaps it, and returns success, expected mmap failure, or hard failure.
- `scan_tree(path, file, offset, length, touch)` recursively finds matching files and applies `map_mem()`.
- `read_rom(path)` enables a PCI ROM by writing `"1"`, reads it into a fixed buffer, and returns bytes read or an error.
- `scan_rom(path, file)` recursively locates ROM files and applies `read_rom()`.
- Global `sum` prevents touched memory reads from being optimized away; global `buf[1024]` is the ROM read buffer.

## Control Flow

`main()` first tests selected `/dev/mem` ranges: low memory, VGA frame buffer mapping without touching, upper legacy memory, and the full first megabyte. It then scans `/sys/class/pci_bus` for `legacy_mem` files over the same ranges, scans `/sys/devices` for `rom` files, and scans `/proc/bus/pci` function files using the same mapping patterns. It prints `PASS` for readable, mappable, or acceptably unmappable regions and `FAIL` for inaccessible cases.

## Dependencies

The program uses standard C/POSIX APIs including `open`, `ioctl`, `mmap`, `munmap`, `scandir`, `lstat`, `read`, `write`, and `fnmatch`. It depends on Linux PCI definitions from `<linux/pci.h>`, `/dev/mem`, sysfs PCI bus/device files, `/proc/bus/pci`, and sufficient permissions to open the relevant files.

## Integration Points

The companion IA-64 Makefile builds this program as a kselftest `TEST_PROGS` entry. At runtime it integrates with kernel `/dev/mem` policy, PCI sysfs resources, PCI ROM enable/read behavior, and `/proc/bus/pci` mmap handling.

## Risks

The test intentionally maps sensitive physical address ranges and reads selected regions, so it needs careful runtime environment control. Some failures are represented by return codes from helper functions, but several scan calls in `main()` do not update the final process return code. `map_mem()` returns without closing the file descriptor on `mmap()` failure. Directory recursion allocates paths manually and returns early on some errors, which can skip cleanup for the current path.

## Test/Build Signals

The program emits `PASS:` and `FAIL:` lines to stderr for each checked region or file. A successful build yields the `aliasing-test` binary through the IA-64 selftest Makefile. Runtime access errors from `open`, `ioctl`, `scandir`, `write`, or `munmap` are printed with `perror()`.

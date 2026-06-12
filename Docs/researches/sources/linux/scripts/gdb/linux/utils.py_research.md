# Research: sources/linux/scripts/gdb/linux/utils.py

## Purpose
`utils.py` is the common support library for Linux GDB scripts, covering cached type lookup, container arithmetic, endian-aware memory reads, target detection, qemu physical-memory mode, vmcore parsing, and pagination handling.

## Important APIs/Data Structures
`CachedType` lazily resolves GDB types and invalidates on new objfiles. Common type accessors return integer and `struct page` types. Other key APIs are `offset_of()`, `container_of()`, `$container_of`, `get_target_endianness()`, `read_memoryview()`, `read_u16/u32/u64/ulong/atomic_long()`, `is_target_arch()`, `get_gdbserver_type()`, `gdb_eval_or_none()`, `qemu_phy_mem_mode()`, `parse_vmcore()`, `get_vmlinux()`, and `pagination_off()`.

## Control Flow
Most helpers perform lazy detection and cache results. Context managers save state, perform a temporary GDB or remote-protocol change, then restore state in `finally`. `get_gdbserver_type()` probes qemu and KGDB and resets its cache on inferior exit.

## Dependencies
The module depends on GDB Python APIs, `contextlib`, `dataclasses`, `re`, and `typing`. It assumes standard Linux type names and GDB support for objfile events where available.

## Integration Points
Nearly every other listed GDB helper imports this file. It is foundational for type resolution, pointer arithmetic, endianness-correct parsing, and safe GDB command output.

## Risks
Cached values can become stale if GDB event support is unavailable. `offset_of()` relies on string formatting of address zero field references. Remote qemu packets may not exist or may fail, and architecture detection depends on GDB's architecture naming.

## Test/Build Signals
Validation comes from broad GDB-script smoke tests: resolving common types, using `$container_of`, reading known memory values in both endian modes, detecting qemu/KGDB, parsing vmcore `KERNELOFFSET`, and confirming pagination restoration after exceptions.

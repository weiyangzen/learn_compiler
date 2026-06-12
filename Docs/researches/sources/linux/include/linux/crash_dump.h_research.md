# Research: sources/linux/include/linux/crash_dump.h

## Purpose
This header declares the crash dump reader side for kdump kernels: locating the previous kernel's ELF core header, reading old memory, managing vmcore callbacks, and adding device dumps.

## Important APIs/data structures
Important globals include `elfcorehdr_addr`, `elfcorehdr_size`, and optional `dm_crypt_keys_addr`. APIs include ELF core header allocation/free/read, old memory remapping, `vmcore_cleanup()`, kdump detection helpers, vmcore usability controls, callback registration, `struct vmcore_range`, range allocation/free helpers, `struct vmcoredd_data`, `vmcore_add_device_dump()`, and `read_from_oldmem()`.

## Control flow
A kdump kernel detects whether it is running from a crash context, validates vmcore usability, reads ELF core metadata, maps old memory into user vmcore reads, and allows callbacks or device dumps to append subsystem-specific data. Range helpers build lists of old-memory intervals.

## Dependencies
It depends on ELF types, vm areas, lists, and iterator interfaces through included or forward-declared kernel types.

## Integration points
The file integrates `/proc/vmcore`, kdump boot parameters, architecture ELF checking, oldmem remap code, device driver dumps, dm-crypt crash metadata, and cleanup on vmcore teardown.

## Risks
Old-memory reads are sensitive to address validation and `userbuf` handling. `is_vmcore_usable()` is an inline state check, so consumers must stop exposing stale dumps after `vmcore_unusable()`. Device dump sizes and buffers must stay valid until captured.

## Test/build signals
Build coverage requires crash dump support and optional proc vmcore/device dump paths. Runtime signals include successful `/proc/vmcore` reads in a kdump kernel, oldmem remap behavior, registered callback invocation, and device dump inclusion.

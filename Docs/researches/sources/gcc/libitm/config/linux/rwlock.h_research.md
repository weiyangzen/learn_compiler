# Research: sources/gcc/libitm/config/linux/rwlock.h

## Purpose
Declares the Linux futex-based `gtm_rwlock` type used to coordinate serial-mode transactions with active readers. The header documents layout constraints that assembly and HTM fast paths rely on.

## Important APIs/Data Structures
The core data structure is `class gtm_rwlock` with atomic members `writers`, `htm_fastpath`, `writer_readers`, and `readers`. Public APIs are `read_lock`, `read_unlock`, `write_lock`, `write_unlock`, `write_upgrade`, `write_upgrade_finish`, plus inline helpers `htm_fastpath_disabled`, `get_htm_fastpath`, and `set_htm_fastpath`.

## Control Flow
The inline HTM helpers expose relaxed-load/write access to the `writers` and `htm_fastpath` fields so hardware-transaction fast paths can cheaply decide whether they may run. The non-inline locking operations are implemented in `config/linux/rwlock.cc`.

## Dependencies
Includes `local_atomic`, `common.h`, and forward-declares `gtm_thread`. `beginend.cc` depends on the class layout because `serial_lock` is a static `gtm_rwlock`, and architecture assembly may assume the first field begins at offset zero.

## Integration Points
This header defines the synchronization primitive at the center of libitm’s serial-mode exclusion on Linux. The `htm_fastpath` field is specifically coupled to HTM support in target headers such as `config/x86/target.h`, `config/powerpc/target.h`, and `config/s390/target.h`.

## Risks
The file warns that the class must remain POD-like with fixed field ordering, so “harmless” refactors can break assembly or custom fast paths. The meaning of `htm_fastpath` is also subtle because it is read outside ordinary reader/writer critical sections.

## Test/Build Signals
Compile-time breakage can show up if layout assumptions are violated, but most issues appear as runtime contention bugs. HTM-enabled tests are particularly useful because they exercise the inline fast-path gating logic declared here.

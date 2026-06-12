# Research: sources/gcc/libgfortran/io/io.h

## Purpose
Defines the internal ABI for libgfortran I/O: parameter blocks passed from generated code, runtime unit state, option enums, helper macros, and cross-file function prototypes for the I/O subsystem.

## Important APIs/Data Structures
- `st_parameter_open`, `st_parameter_inquire`, `st_parameter_dt`, `st_parameter_wait`: frontend-visible call frames for the major I/O statement families.
- `gfc_unit`: central runtime object representing an open or internal unit, including stream handle, file flags, buffering, async state, record bookkeeping, and list-read worker function pointers.
- `unit_flags` plus enums such as `unit_access`, `unit_form`, `unit_decimal`, `unit_round`, `unit_share`, `unit_cc`: normalized runtime forms of `OPEN` and transfer modes.
- `namelist_info`, `array_loop_spec`, `gfc_class`, `format_hash_entry`: metadata used by namelist, formatted I/O, DTIO, and array traversal.
- Helper macros like `is_array_io`, `is_internal_unit`, `is_stream_io`, and `is_char4_unit` encapsulate common mode checks.
- Prototypes near the end tie the subsystem together across `open.c`, `read.c`, `list_read.c`, `write.c`, `transfer.c`, `unit.c`, and `lock.c`.

## Control Flow
- This header does not execute logic, but it defines the state layout that all runtime control flow assumes.
- Generated frontend calls populate `st_parameter_*` structs and set `IOPARM_*` bitfields; runtime entry points decode those fields exactly as laid out here.
- `st_parameter_dt.u.p` is the critical private transfer state. It tracks current unit, mode, blank/sign/advance status, repeat counts, temporary storage, namelist parsing flags, DTIO nesting, and line/read buffers.
- `gfc_unit` carries persistent connection state across statements, including locking, record/stream positions, internal unit descriptors, format caches, and buffer/worker hooks used by list-directed reading.
- The final prototype section advertises which source file owns each service, making this header the coupling map for the whole I/O subsystem.

## Dependencies
- Includes `libgfortran.h` for base runtime types and `gthr.h` for threading primitives.
- Uses locale types and optional POSIX 2008 locale APIs.
- Refers to many subsystem-specific types declared elsewhere, such as `stream`, `fnode`, `format_data`, `descriptor_dimension`, and `gfc_array_char`.

## Integration Points
- Frontend-generated GCC Fortran code must stay ABI-synchronized with these layouts, especially the `st_parameter_*` structures and `IOPARM_*` bits.
- Every I/O implementation file includes this header and depends on the exact enum values, flag positions, and buffer field meanings declared here.
- Threading, async I/O, internal unit handling, namelist traversal, DTIO callbacks, and format parsing all meet at this header.

## Risks
- This is a high-coupling header: any field reorder, enum change, or flag mismatch can silently break ABI compatibility with compiler-generated callers.
- `st_parameter_dt.u.p` is dense and stateful; many booleans have subtle semantics that are shared across formatted, list-directed, and namelist paths.
- Cross-file invariants are only documented implicitly by field names and comments, so maintenance errors can emerge far from the declaration site.
- The compile-time pad-size assertion prevents one class of ABI breakage, but not semantic drift between the compiler and runtime.

## Test/Build Signals
- The header contains explicit ABI guardrails such as `check_st_parameter_dt`.
- Heavy conditional compilation (`HAVE_POSIX_2008_LOCALE`, atomic support, thread primitive variants, real kind support) signals platform-sensitive builds.
- Prototype clustering by source file acts as a build map: if a subsystem changes ownership or signature, this header must change in lockstep.
- No tests were run here; practical validation would rely on broad libgfortran build coverage because nearly every I/O path includes this header.

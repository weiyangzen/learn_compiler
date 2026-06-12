# Research: sources/linux/tools/perf/util/jitdump.c

## Purpose
Parses jitdump files emitted by JIT runtimes and injects generated ELF images plus MMAP2 records into perf data so JIT code can be symbolized.

## Important APIs/Data Structures
`struct jit_buf_desc` carries session/output/machine context, namespace info, input file, endianness and timestamp mode, pending debug/unwind payloads, output directory, and byte accounting. `struct jit_tool` wraps perf tool/data state for injection. Key functions are `jit_process()`, `jit_open()`, `jit_get_next_entry()`, `jit_process_dump()`, `jit_repipe_code_load()`, `jit_repipe_code_move()`, `jit_repipe_debug_info()`, and `jit_repipe_unwinding_info()`.

## Control Flow
`jit_process()` first detects `/jit-<pid>.dump` marker mmaps, handles pid namespaces, initializes a descriptor, and calls `jit_inject()`. Opening validates the jitdump header, byte-swaps cross-endian dumps, checks version/flags, validates timestamp mode, locks the file, and records its directory. The parser reads each record prefix and payload, byte-swaps known record types, and dispatches LOAD/MOVE/DEBUG_INFO/UNWINDING_INFO. LOAD emits an ELF with code/debug/unwind data, synthesizes and processes a MMAP2 event, writes it to output, and marks the DSO hit for build-id emission. MOVE emits a new MMAP2 for relocated code. Non-marker anon/memfd mappings can be stripped once a pid's jitdump was processed.

## Dependencies
Depends on perf event/session/evlist/machine/thread/dso/build-id helpers, namespace helpers, TSC conversion, jitdump format definitions, genelf ELF writer, file locking, mmap/stat syscalls, and ELF constants.

## Integration Points
Integrates with `perf inject --jit` and perf data post-processing. It turns runtime-specific jitdump records into normal perf MMAP2 records and generated `jitted-<pid>-<index>.so` files that symbol, addr2line, and build-id flows can consume.

## Risks
Header parsing has several edge cases: an apparent realloc/read size bug around extra header bytes would be dangerous if nonstandard header sizes appear; malformed record sizes can stop parsing; large code/debug/unwind payloads allocate memory directly from file-provided sizes. Timestamp conversion requires compatible time conversion data for arch timestamps. Namespace path handling and pid matching are subtle for containers. Generated files are unlinked only on ELF write failure, so stale files can remain between runs.

## Test/Build Signals
Build requires genelf and JIT support objects. Runtime signals include `jit marker found`, generated `jitted-*.so` files, injected MMAP2 records, and build-id hits. Tests should cover same-endian and swapped headers, arch timestamp conversion, debug and unwinding records preceding LOAD, MOVE records, pid namespace matching, anon/memfd stripping, and malformed jitdump rejection.

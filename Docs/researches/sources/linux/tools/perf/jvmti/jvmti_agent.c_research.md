# Research: sources/linux/tools/perf/jvmti/jvmti_agent.c

## Purpose

`jvmti_agent.c` implements the low-level jitdump writer used by perf's JVMTI agent. It creates a per-process jitdump file, emits the jitdump header and records for generated Java/JIT code, writes optional source debug information, and mmaps the jitdump file as an executable marker so perf records can discover it.

## Important APIs/Data Structures

- Public functions from `jvmti_agent.h`: `jvmti_open()`, `jvmti_close()`, `jvmti_write_code()`, and `jvmti_write_debug_info()`.
- Global state includes `jit_path`, `marker_addr`, `use_arch_timestamp`, and `perf_clk_id`.
- Jitdump record structures come from `../util/jitdump.h`: `jitheader`, `jr_code_load`, `jr_code_close`, `jr_code_debug_info`, and `debug_entry`.
- `jvmti_line_info_t` entries carry PC, source line, discriminator, and JVMTI method id.

## Control Flow

`jvmti_open()` initializes timestamp mode, creates `$JITDUMPDIR/.debug/jit/<date>.XXXXXXXX` or `$HOME/.debug/jit/...`, opens `jit-<pid>.dump`, mmaps it executable as a perf marker, fills a jitdump header including ELF machine id from `/proc/self/exe`, and writes the header. `jvmti_write_code()` skips zero-sized code, builds a `JIT_CODE_LOAD` record with pid/tid/vma/code index, then writes the record, symbol name, and optional code bytes under `flockfile()`. `jvmti_write_debug_info()` writes one `JIT_CODE_DEBUG_INFO` record followed by address/line/discriminator/file tuples, also under the file lock. `jvmti_close()` writes `JIT_CODE_CLOSE`, closes the file, and unmaps the marker.

## Dependencies

- Standard POSIX file, directory, mmap, clock, and syscall APIs.
- Linux `gettid` syscall when libc lacks `gettid()`.
- `jvmti.h` types through `jvmti_agent.h`.
- Perf jitdump format definitions in `util/jitdump.h`.
- Optional x86 `rdtsc` for `JITDUMP_USE_ARCH_TIMESTAMP`.

## Integration Points

- Called by `libjvmti.c` from JVMTI event callbacks.
- The executable mmap of the jitdump file creates an MMAP record that later perf report/annotate can use to find JIT metadata.
- Environment variables `JITDUMPDIR`, `HOME`, and `JITDUMP_USE_ARCH_TIMESTAMP` affect output path and timestamp source.

## Risks

- Some error paths after opening the dump file do not close the raw fd before returning NULL, especially marker-map failure.
- `marker_addr` is compared against NULL, but `mmap()` failure returns `MAP_FAILED`; failed setup paths must avoid later unmap misuse.
- Multi-threaded writes rely on `flockfile()` around record emission and code index increment.
- Path construction is bounded by `PATH_MAX`; long environment paths cause setup failure.
- `perf_get_timestamp()` returning 0 only warns and does not abort, so consumers may see low-quality timestamps.

## Test/Build Signals

- Loading the JVMTI agent should print the jitdump path and create a file under `.debug/jit`.
- `perf record` should capture an executable MMAP marker for the jitdump file.
- Generated Java methods should produce `JIT_CODE_LOAD` records; line-capable builds should also produce `JIT_CODE_DEBUG_INFO`.
- Builds require a JVMTI-capable JDK header setup and perf jitdump definitions.

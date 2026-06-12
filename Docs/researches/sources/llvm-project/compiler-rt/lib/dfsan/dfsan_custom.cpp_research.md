# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_custom.cpp

## Purpose
`dfsan_custom.cpp` implements DFSan's custom ABI wrappers listed in `done_abilist.txt`. These wrappers manually propagate, clear, or synthesize labels and origins for libc, pthread, signal, socket, formatting, scanning, and sanitizer-coverage functions whose taint behavior cannot be represented by simple functional/discard rules.

## Important APIs/Data Structures
- `__dfsw_*` wrappers implement DFSan's label-only ABI and `__dfso_*` wrappers implement the origin-tracking ABI.
- `SignalSpinLocker`, `SignalHandlerScope`, `ScopedClearThreadLocalState`, and `sigactions[]` manage wrapped signal callbacks and DFSan TLS cleanup.
- `DFsanThreadStartFunc()` and `dfsan_pthread_create()` create and initialize DFSan thread state before calling user thread functions.
- `Formatter` and `format_buffer()` implement `sprintf`/`snprintf` label propagation by tokenizing format directives.
- `Scanner` and `scan_buffer()` implement `sscanf` propagation from input text into destination varargs.
- Weak hook declarations allow external observers for operations such as `memcmp`, `strcmp`, and `strncmp`.
- Write callback state stores a user callback installed by `dfsan_set_write_callback()` and manually seeds argument TLS before invoking it.

## Control Flow
Most wrappers call the real libc function, then update labels and origins on outputs. Pure system outputs such as `stat`, `read`, `clock_gettime`, `getcwd`, `poll`, and socket address queries clear output labels. Data-transfer functions such as `memcpy`, `memmove`, `strcpy`, `strncpy`, `strcat`, and `strdup` copy shadow and, when using `__dfso_*`, origins. Comparison and search wrappers compute the number of bytes read and either return zero labels in strict dependency mode or union labels from examined input bytes.

Callback wrappers add additional control flow. `pthread_create` allocates a `DFsanThread`, blocks signals while launching it, then the trampoline initializes stack/TLS shadow before running the user start routine. `sigaction` and `signal` replace user handlers with DFSan trampolines that clear system-provided argument labels, enter signal-handler state, and invoke the saved callback. `dl_iterate_phdr` clears loader-provided metadata before calling the user's callback. `fork` with origins locks `StackDepot` and `ChainedOriginDepot` before forking and unlocks after in both parent and child.

Formatting and scanning wrappers parse directives one chunk at a time. Output formatting labels each emitted region according to the corresponding vararg or source string. Scanning reads labels from the matched input substring and applies them to destination objects.

## Dependencies
- Uses DFSan runtime APIs from `dfsan.h`, flags from `dfsan_flags.h`, thread state from `dfsan_thread.h`, and fork origin depot hooks from `dfsan_chained_origin_depot.h`.
- Uses sanitizer_common helpers for memory operations, Linux dynamic loader utilities, stack depot locking, and signal/thread utilities.
- Depends on many libc/POSIX headers and symbols: strings, memory, `pthread`, `signal`, sockets, `poll`, `select`, `dlopen`, `dl_iterate_phdr`, `getpwuid_r`, and time/resource APIs.
- Must match function categories and names in `done_abilist.txt`.

## Integration Points
- The DFSan instrumentation pass rewrites calls to custom functions to the `__dfsw_*` or `__dfso_*` symbols declared by the ABI list.
- `dfsan_interceptors.cpp` handles allocator and mmap-style interception, while this file handles higher-level custom wrapper semantics.
- `DFsanThread` integration keeps thread stacks, TLS, and signal-handler state compatible with label propagation.
- LibFuzzer/sanitizer coverage symbols are given weak empty definitions to satisfy instrumented builds when no coverage runtime supplies them.

## Risks
- Wrapper signatures must exactly match the DFSan ABI and `done_abilist.txt`; a mismatch causes link failures or corrupted TLS/varargs.
- Format and scan support is intentionally partial and warns in comments that positional arguments are unsupported.
- Signal wrappers trade exact TLS restoration for async-signal safety by clearing TLS after callbacks, which can under-taint interrupted computations.
- Strict dependency mode changes comparison/search taint semantics; tests must account for both conservative and strict propagation behavior.
- Some weak libc symbols, such as `getentropy` and `_dl_get_tls_static_info`, depend on glibc version availability.

## Test/Build Signals
- `scripts/check_custom_wrappers.sh` and abilist-based tests should catch missing custom wrappers.
- DFSan lit tests typically exercise string comparisons, memory copies, `pthread_create`, signal callbacks, formatting/scanning, origin tracking, and IO label clearing.
- Build signals include availability of platform headers, glibc weak symbols, and sanitizer_common Linux helper APIs.

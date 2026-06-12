# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors.inc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_851b1fb81b0a_0001: lines 1-7254
- chunk_4a6806fe6473_0002: lines 7255-10719

## Synthesized Findings

### chunk_851b1fb81b0a_0001 lines 1-7254

# Chunk Research: chunk_851b1fb81b0a_0001

Source: `sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors.inc`
Line range: 1-7254

## Scope

This chunk is the opening and first large body of LLVM compiler-rt's shared sanitizer interceptor include. It is not a standalone translation unit: sanitizer tools include it after defining tool-specific `COMMON_INTERCEPTOR_*`, `INTERCEPTOR`, `REAL`, `WRAP`, and interception-registration macros. The chunk establishes platform symbol remapping, default hook macros, shared metadata helpers, then defines many conditional interceptors for libc/libpthread/libdl/network/filesystem/time/string/stdio/XDR/TLS/semaphore/stat APIs. Each interceptor is gated by `SANITIZER_INTERCEPT_*` or platform macros and paired with an `INIT_*` macro used by later initialization code.

The chunk ends exactly at line 7254 in the opening of the `wcslen` interceptor. The wide-character interceptor body and the rest of the file continue outside this chunk.

## APIs And Interceptor Groups

The first section declares the file contract for includers: they must provide `COMMON_INTERCEPTOR_ENTER`, memory range marking hooks, fd/dir synchronization hooks, thread-name hooks, dynamic-loader hooks, mmap/munmap implementations, string-copy hooks, and strerror hooks. Defaults are provided for optional hooks such as `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, `COMMON_INTERCEPTOR_UNPOISON_PARAM`, file open/close/library hooks, `COMMON_INTERCEPTOR_GET_TLS_RANGE`, acquire/release, user callback boundaries, mmap/munmap fallback behavior, `COMMON_INTERCEPTOR_COPY_STRING`, `COMMON_INTERCEPTOR_STRNDUP_IMPL`, and `COMMON_INTERCEPTOR_STRERROR`.

Platform remapping in the prologue adjusts intercepted symbol names for FreeBSD, NetBSD time/versioned libc symbols, Linux sparc32 `__nldbl_*` stdio variants, and musl 32-bit time64 symbols. This makes the later plain interceptor names resolve to ABI-correct symbols for the target libc.

The string and memory family covers `strlen`, `strnlen`, `strndup`, `__strndup`, `textdomain`, `strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`, `strstr`, `strcasestr`, `strtok`, `memmem`, `strchr`, `strchrnul`, `strrchr`, `strspn`, `strcspn`, `strpbrk`, `memcmp`, `bcmp`, `memchr`, and `memrchr`. These interceptors usually compute the actually inspected prefix, mark it with `COMMON_INTERCEPTOR_READ_RANGE` or `COMMON_INTERCEPTOR_READ_STRING`, and call weak hooks for selected comparisons/searches.

The numeric/math/output-parameter family includes `frexp`, `frexpf`, `frexpl`, `modf`, `modff`, `modfl`, `sincos*`, `remquo*`, `lgamma*`, `lgamma*_r`, `drand48_r`, `lrand48_r`, `rand_r`, and `random_r`. Their common role is marking pointer out-parameters as written and, where needed, marking global `signgam`.

The fd and stream I/O family includes `read`, `pread`, `pread64`, `readv`, `preadv`, `preadv64`, `fread`, `write`, `pwrite`, `pwrite64`, `writev`, `pwritev`, `pwritev64`, `fwrite`, `fgets`, `fputs`, `puts`, `getline`, `getdelim`, `__getdelim`, `iconv`, process-VM read/write, `recv`, `recvfrom`, `send`, `sendto`, `recvmsg`, `recvmmsg`, `sendmsg`, `sendmmsg`, SysV message queue `msgsnd`/`msgrcv`, and eventfd helpers. Vector I/O is shared through `write_iovec` and `read_iovec`; message-header I/O uses `write_msghdr`, `read_msghdr`, and `read_msghdr_control`.

The format I/O family includes scanf/printf variants. When either family is enabled, this chunk includes `sanitizer_common_interceptors_format.inc`. Scanf interceptors wrap `vscanf`, `vsscanf`, `vfscanf`, C99 and C23 variants, and non-variadic frontends; they call `scanf_common` after successful real calls. Printf interceptors wrap `vprintf`, `vfprintf`, `vsnprintf`, `vsprintf`, checked glibc variants, locale variants, `vasprintf`, C99 variants, and the non-variadic frontends; they call `printf_common` when `common_flags()->check_printf` is set and mark output buffers.

The time/process/thread/synchronization family includes `prctl`, `time`, localtime/gmtime/ctime/asctime/mktime variants, `strptime`, `clock_getres`, `clock_gettime`, `clock_settime`, `clock_getcpuclockid`, `pthread_getcpuclockid`, `timer_create/delete/gettime/settime`, `getitimer`, `setitimer`, `timespec_get`, wait/waitid/waitpid/wait3/wait4, `posix_spawn`, `posix_spawnp`, pthread scheduler and attribute getters, pthread affinity getters, pthread name get/set, pthread cancel state/type setters, semaphores, `sigwait`, `sigwaitinfo`, `sigtimedwait`, sigset operations, sigpending, sigprocmask, pthread_sigmask, and `_exit`.

The filesystem, dynamic-loader, and process-environment family includes `glob`, `glob64`, `opendir`, `readdir`, `readdir_r`, `readdir64`, `readdir64_r`, `getcwd`, `get_current_dir_name`, `realpath`, `canonicalize_file_name`, `confstr`, `tmpnam`, `tmpnam_r`, `ptsname`, `ptsname_r`, `ttyname`, `ttyname_r`, `tempnam`, `fopen`, `fdopen`, `freopen`, `flopen`, `flopenat`, `fopen64`, `freopen64`, `open_memstream`, `open_wmemstream`, `fmemopen`, libio internals, `fflush`, `fclose`, `dlopen`, `dlclose`, `getpass`, `ctermid`, `ctermid_r`, `stat`, `stat64`, `lstat`, `lstat64`, glibc `__xstat`/`__lxstat` variants, `statfs`, `statfs64`, `statvfs`, `statvfs64`, mount-entry APIs, `wordexp`, `scandir`, `scandir64`, and `getloadavg`.

The network/name-service and system-information family includes `inet_ntop`, `inet_pton`, `inet_aton`, `getaddrinfo`, `getnameinfo`, `getsockname`, `getpeername`, `getsockopt`, `accept`, `accept4`, `paccept`, `gethostbyname`, `gethostbyaddr`, `gethostent`, `gethostbyname2`, reentrant host lookup variants, `getifaddrs`, `if_indextoname`, `if_nametoindex`, ether conversion/host lookup helpers, `capget`, `capset`, `shmctl`, `sysinfo`, `ptrace`, extended attributes, and residual uid/gid getters.

Specialized serialization and callback APIs include XDR creation and primitive codecs, `xdr_bytes`, `xdr_string`, `xdrrec_create`, `xdr_destroy`, `tsearch`, `fopencookie`, obstack initialization/newchunk functions, and TLS resolver interceptors for `__tls_get_addr`, PowerPC `__tls_get_addr_opt`, and s390 `__tls_get_offset`/`__tls_get_addr_internal`.

## Control Flow

The dominant control-flow pattern is preprocessor selection followed by simple runtime wrapping:

1. If an interceptor macro is enabled, define `INTERCEPTOR(...)`.
2. Enter tool-specific interceptor context with `COMMON_INTERCEPTOR_ENTER` or `COMMON_INTERCEPTOR_ENTER_NOIGNORE`.
3. Mark input ranges before or after the real call, depending on whether the real libc call may inspect input or produce output.
4. Call `REAL(fn)` or `COMMON_INTERCEPTOR_BLOCK_REAL(fn)` for blocking calls.
5. Mark outputs as written or initialized on success.
6. Update fd, synchronization, symbolizer, or metadata side effects.
7. Define `INIT_*` as one or more `COMMON_INTERCEPT_FUNCTION*` registrations; otherwise define it empty.

String comparison/search interceptors sometimes avoid the real libc call and reproduce the comparison up to the decisive byte. This lets them mark only the actually observed memory when strict modes are disabled, while strict string/memcmp flags force larger reads.

Varargs interceptors use macro bodies to keep `va_start`, `va_copy`, and forwarding consistent. Scanf variants duplicate the argument list before the real call so `scanf_common` can inspect conversion outputs afterward. Printf variants duplicate arguments before optional format validation and then mark output buffers such as `sprintf`/`snprintf` destinations or `asprintf` allocations.

Blocking I/O and wait operations use `COMMON_INTERCEPTOR_BLOCK_REAL`, allowing sanitizer runtimes to treat those calls specially. Read-like operations acquire fd synchronization after successful reads; write-like operations release fd synchronization before blocking writes and optionally check sent buffers under `common_flags()->intercept_send`.

Several wrappers intentionally call the real function before checking/writing shadow state because the real implementation creates or sizes the output (`getline`, `realpath`, `getifaddrs`, resolver APIs, stat APIs). Many such sites carry the same ASan FIXME warning: a real libc write into freed memory can corrupt allocator metadata before the interceptor reports or marks it.

The dynamic-loader interceptors use `COMMON_INTERCEPTOR_ENTER_NOIGNORE`, invalidate the symbolizer module list after `dlopen`/`dlclose`, and notify optional library-loaded/unloaded hooks. The static-sanitizer test-only branch in `dlopen` can replace a filename matching the main program path with `RTLD_DEFAULT`.

The `prctl` interceptor has an AArch64-specific wrapper macro that applies branch-protection attributes to avoid pointer-authentication crashes for `PR_PAC_RESET_KEYS`. Its runtime branch handles thread names, VMA names, scheduler-core output, parent-death signal output, and glibc seccomp filter reads.

## State Mutations

Global and static state introduced or touched in this chunk includes:

- `interceptor_metadata_map`, an `AddrHashMap<CommonInterceptorMetadata, 31051>` keyed by `FILE *`, used to remember `open_memstream`/`open_wmemstream` output pointer and size locations until `fflush`/`fclose`.
- `pglob_copy`, a thread-local pointer used while wrapping `glob` alternate directory callbacks.
- `xdrrec_wrap_map`, an `AddrHashMap<XdrRecWrapper *, 11>` keyed by `XDR::x_private`, used to free heap callback wrappers when `xdr_destroy` runs.
- `WrappedCookie` heap allocations for `fopencookie`, freed only through the wrapped close callback.
- `DTLS` dynamic TLS bookkeeping, updated through `DTLS_on_tls_get_addr` and followed by initialization of newly allocated TLS blocks.
- An atomic one-time print flag inside `MlockIsUnsupported`, suppressing repeated mlock warning output.
- External or libc-owned static buffers initialized by calls such as `strerror`, locale functions, time conversion functions, resolver APIs, `tmpnam`, `ptsname`, `ttyname`, `getpass`, and utmp/utmpx getters.

Tool-visible state changes are expressed through hook macros: memory poisoning/unpoisoning, fd acquire/release/access, directory acquire, file open/close, synchronization acquire/release for semaphores, thread name updates, dynamic-library load/unload notifications, and user callback boundaries.

Some interceptors deliberately mutate user-visible arguments. `time` writes a locally obtained time back to the user pointer only after confirming success. `timespec_get`, `wcrtomb`, and `wctomb` use local scratch buffers before copying to user storage. `realpath` allocates a buffer with `WRAP(malloc)` when the caller passed a null destination, then frees it on failure. `sem_init` zeroes the semaphore object before calling the real function to avoid old glibc semaphore-version behavior.

## Dependencies

This chunk depends on compiler-rt interception infrastructure from `interception/interception.h` and sanitizer common headers for platform limits, symbolization, dynamic loading, errno, TLS, address hash maps, and internal allocation/string/memory helpers. It relies heavily on types and size constants from `sanitizer_platform_limits_posix.h`, such as `__sanitizer_FILE`, `__sanitizer_iovec`, `__sanitizer_msghdr`, `struct_timespec_sz`, `struct_stat_sz`, `siginfo_t_sz`, and many platform-specific structure sizes.

The include-time environment must define or provide `COMMON_INTERCEPTOR_ENTER`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_FD_ACQUIRE`, `COMMON_INTERCEPTOR_FD_RELEASE`, `COMMON_INTERCEPTOR_BLOCK_REAL`, `COMMON_INTERCEPT_FUNCTION`, `INTERCEPTOR`, `INTERCEPTOR_WITH_SUFFIX`, `REAL`, `WRAP`, `GET_CALLER_PC`, and related sanitizer macros. Optional weak hooks are emitted through `SANITIZER_INTERFACE_WEAK_DEF` when `SANITIZER_INTERCEPTOR_HOOKS` is enabled.

Runtime dependencies include `common_flags()` for policy switches (`intercept_strlen`, `intercept_strcmp`, `strict_string_checks`, `strict_memcmp`, `intercept_send`, `check_printf`, `handle_ioctl`, `intercept_stat`, and others), `Symbolizer::GetOrInit()`, `CheckNoDeepBind`, `DladdrSelfFName`, `InternalAlloc`, `InternalFree`, `GetPageSizeCached`, `ToLower`, and internal libc-like helpers such as `internal_strlen`, `internal_strnlen`, `internal_memcpy`, `internal_memcmp`, and `internal_snprintf`.

Several sub-includes are required only under feature gates: `sanitizer_common_interceptors_format.inc` for scanf/printf format analysis, `sanitizer_common_interceptors_ioctl.inc`, and `sanitizer_interceptors_ioctl_netbsd.inc` for ioctl decoding. The chunk also depends on libc and OS ABI details for versioned symbols, s390 inline assembly, PowerPC TLS aliases, AArch64 branch-protection attributes, glibc `__isoc99`/`__isoc23` symbols, and musl time64 remaps.

## Risks And Edge Cases

- The file is macro-configured include code, so behavior changes depending on the including sanitizer and target platform. A locally correct interceptor can become unavailable, renamed, or ABI-incompatible under a different `SANITIZER_INTERCEPT_*` matrix.
- Many interceptors include explicit FIXME comments that a `REAL()` call may write to freed memory and corrupt ASan metadata before sanitizer bookkeeping can run. This affects a broad set of output-producing libc calls.
- Initialization ordering is fragile for early string/TLS/time calls. Some interceptors use `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED` and internal fallbacks, but most assume the real symbol and common runtime are ready.
- Range-size choices are security- and correctness-sensitive. Examples include strict versus non-strict string/memcmp checking, resolver structures with nested pointer arrays, sockaddr sizes that may include padding, and control-message parsing in `sendmsg`.
- Varargs wrappers depend on exact ABI-compatible forwarding. Incorrect `va_copy`/`va_end` handling or C99/C23/nldbl symbol mapping can break format interceptors in platform-specific ways.
- Stateful callback wrappers must be paired with cleanup. `xdrrec_create` allocates wrapper data and expects `xdr_destroy`; `fopencookie` expects the wrapped close callback; `open_memstream` metadata expects `fclose`. Missing cleanup can leak internal allocations or leave stale map entries.
- `glob` alternate directory function wrapping uses a thread-local pointer while the real `glob` executes. Reentrant or unusual callback behavior could stress that single active `pglob_copy` assumption.
- Several interceptors intentionally do not inspect padding (`setitimer`, `sendto` destination addresses, some sockaddr structures) to avoid false positives, which can leave real kernel/libc reads only approximately modeled.
- Platform special cases are easy to regress: AArch64 pointer authentication in `prctl`, s390 TLS resolver assembly, FreeBSD 32-bit `waitid`, Android `__wait4`, NetBSD versioned names and ctype arrays, and glibc versioned fallback lookups all encode target-specific ABI knowledge.
- Some functions intentionally change semantics for sanitizer safety. The mlock family returns success without locking memory after printing a one-time message, and `mcheck`/`mcheck_pedantic`/`mprobe` return neutral values instead of using glibc malloc checking.

## Unresolved Cross-Chunk References

- The chunk ends at the start of `wcslen`; the wide-character string interceptors and all later initialization aggregation are outside this line range.
- The final common interceptor initialization function or macro list that invokes all `INIT_*` macros is not in this chunk, so this report cannot confirm which enabled groups are registered in which order.
- The including sanitizer runtimes define the core `COMMON_INTERCEPTOR_*` hooks; exact effects for ASan, TSan, MSan, and other tools require their including files outside this chunk.
- `sanitizer_common_interceptors_format.inc`, ioctl descriptor tables, and platform limit definitions are referenced but not expanded here.
- Metadata-map initialization for `interceptor_metadata_map` is not visible in these lines, though the map is used by `open_memstream`, `fflush`, and `fclose`.
- Later chunks likely continue filesystem, wide-character, process, and final registration behavior after line 7254; any whole-file conclusions about complete API coverage must wait for those chunks.


### chunk_4a6806fe6473_0002 lines 7255-10719

# Chunk Research: chunk_4a6806fe6473_0002

Source path: `sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common_interceptors.inc`
Line range: 7255-10719

## Scope

This chunk is the final large body of common sanitizer interceptors in `sanitizer_common_interceptors.inc`, plus the `InitializeCommonInterceptors()` registration sequence. The chunk starts inside the `SANITIZER_INTERCEPT_WCSLEN` block, after the `wcslen` interceptor's opening lines, and ends at the closing brace of `InitializeCommonInterceptors()`.

The dominant pattern is platform/feature-gated wrappers around libc, BSD, NetBSD, FreeBSD, Linux, and crypto/hash helper APIs. Each wrapper enters sanitizer interceptor context, marks input memory as read, delegates to the real libc/kernel-facing function, then marks output memory or file descriptor state as initialized/acquired/released.

## APIs Covered

Wide-character and transform APIs:

- `wcslen`, `wcsnlen`, `wcscat`, `wcsncat`, `wcsdup`
- `strxfrm`, `strxfrm_l`, `__strxfrm_l`, `wcsxfrm`, `wcsxfrm_l`, `__wcsxfrm_l`

User/group, path, file handle, and filesystem APIs:

- `acct`, `user_from_uid`, `uid_from_user`, `group_from_gid`, `gid_from_group`
- `access`, `faccessat`, `getgrouplist`, `getgroupmembership`
- `readlink`, `readlinkat`, `name_to_handle_at`, `open_by_handle_at`
- `getmntinfo`, `getvfsstat`, `statvfs1`, `fstatvfs1`, `getfsent`, `getfsspec`, `getfsfile`
- `fdevname`, `fdevname_r`, `freadlink`

String and BSD utility APIs:

- `strlcpy`, `strlcat`, `devname`, `devname_r`, `fgetln`, `strmode`
- tty/protocol/network database APIs: `getttyent`, `getttynam`, `setttyentpath`, `getprotoent`, `getprotobyname`, `getprotobynumber`, and reentrant protoent variants
- netent APIs: `getnetent`, `getnetbyname`, `getnetbyaddr`
- regex APIs: `regcomp`, `regexec`, `regerror`, `regfree`, `regnsub`, `regasub`
- `fts_open`, `fts_read`, `fts_children`, `fts_set`, `fts_close`
- `vis`/`unvis` family: `vis`, `nvis`, `strvis`, `stravis`, `strnvis`, `strvisx`, `strnvisx`, `strenvisx`, `svis`, `snvis`, `strsvis`, `strsnvis`, `strsvisx`, `strsnvisx`, `strsenvisx`, `unvis`, `strunvis`, `strnunvis`, `strunvisx`, `strnunvisx`
- `StringList` APIs: `sl_init`, `sl_add`, `sl_find`, `sl_free`
- constant database APIs: `cdbr_*`, `cdbw_*`

Memory mapping, stdio, process, random, and search/sort APIs:

- `mmap`, `munmap`, `mprotect`, `mmap64`
- `setvbuf`, `setbuf`, `setbuffer`, `setlinebuf`
- `popen`, `popenve`, `pclose`
- `funopen`, `funopen2` and local callback wrappers for their read/write/seek/flush/close callbacks
- `getrandom`, `getentropy`, `arc4random_buf`, `arc4random_addrandom`
- `qsort_r`, `qsort`, `bsearch`
- `fseek`, `fseeko`, `ftell`, `ftello`, `rewind`, `fgetpos`, `fsetpos`

System control, OS, and platform-specific APIs:

- `sysctl`, `sysctlbyname`, `sysctlnametomib`, `asysctl`, `asysctlbyname`, `sysctlgetmibinfo`
- `nl_langinfo`, `modctl`, `strtonum`, `fparseln`, `strtoi`, `strtou`
- Capsicum APIs: `cap_rights_*`, `cap_ioctls_*`
- `sigaltstack`, `procctl`, `uname`, `__xuname`, `argp_parse`, `cpuset_getaffinity`
- vector I/O additions: `preadv2`, `pwritev2`
- reentrant service database APIs: `getservent_r`, `getservbyname_r`, `getservbyport_r`

Digest/hash APIs:

- `mi_vector_hash`
- SHA1: `SHA1Init`, `SHA1Update`, `SHA1Final`, `SHA1Transform`, `SHA1End`, `SHA1File`, `SHA1FileChunk`, `SHA1Data`
- MD4: `MD4Init`, `MD4Update`, `MD4Final`, `MD4End`, `MD4File`, `MD4Data`
- RMD160: `RMD160Init`, `RMD160Update`, `RMD160Final`, `RMD160Transform`, `RMD160End`, `RMD160File`, `RMD160FileChunk`, `RMD160Data`
- MD2: `MD2Init`, `MD2Update`, `MD2Final`, `MD2End`, `MD2File`, `MD2Data`

## Control Flow

Most interceptors follow a four-step flow:

1. Declare `void *ctx` and call `COMMON_INTERCEPTOR_ENTER(ctx, function, args...)`.
2. Validate observable input memory with `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_READ_STRING`, `COMMON_INTERCEPTOR_FD_ACCESS`, or helper routines such as `read_iovec`.
3. Call the underlying implementation through `REAL(function)`, `WRAP(function)`, `COMMON_INTERCEPTOR_BLOCK_REAL(function)`, or internal fallbacks when the sanitizer runtime is not initialized.
4. Mark outputs as initialized using `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_COPY_STRING`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, file metadata/file descriptor hooks, or helper routines such as `write_iovec`.

Several interceptors have non-trivial local control flow:

- `strlcat` computes the bounded destination length, reads the existing destination string, then delegates the append operation through `WRAP(strlcpy)(dst + len, src, size - len)`.
- `mmap`, `mmap64`, and `mprotect` check `common_flags()->detect_write_exec` and call `ReportMmapWriteExec`; `mmap`/`munmap`/`mprotect` use internal syscalls while the interceptor runtime is uninitialized.
- `name_to_handle_at` and `open_by_handle_at` reinterpret `struct file_handle *` as `__sanitizer_file_handle *` to model variable-length `f_handle` payloads based on `handle_bytes`.
- `sysctl` and related APIs read length pointers before the real call and only mark old output buffers when the call succeeds.
- `modctl` dispatches on operation constants and handles load/unload/stat/exists shapes differently; `modctl_stat` preserves the pre-call iovec length to bound the post-call write range.
- `funopen` and `funopen2` allocate wrapped cookie structs, replace user callbacks with local wrappers, and free the wrapped cookie in wrapped close callbacks.
- `getrandom` chooses blocking or non-blocking real-call handling based on a local `GRND_NONBLOCK` constant.
- `qsort_r` wraps the comparator through a parameter struct, pre-runs adjacent comparator calls to expose memory issues, then marks the sorted array written.
- `qsort` has two implementations depending on `SANITIZER_INTERCEPT_QSORT_R`: either delegates to wrapped `qsort_r`, or uses thread-local comparator/element-size state and handles recursive/interposable qsort calls.
- `bsearch` wraps the key in a parameter struct so its comparator can recover the original user key while matching libc's comparator ABI.
- `InitializeCommonInterceptors()` constructs the POSIX metadata map, initializes memintrinsic interceptors, then invokes every `INIT_*` macro from earlier chunks and this chunk.

## State and Memory Modeling

Persistent/global state visible in this chunk:

- `interceptor_metadata_map` is placement-new initialized inside `InitializeCommonInterceptors()` under `SI_POSIX`.
- `funopen`/`funopen2` allocate `WrappedFunopenCookie`/`WrappedFunopen2Cookie` with `InternalAlloc`; wrapped close callbacks free them with `InternalFree`.
- The fallback `qsort` interceptor stores comparator and element size in `THREADLOCAL` variables `qsort_compar` and `qsort_size`.
- FILE-related interceptors use metadata state through `COMMON_INTERCEPTOR_FILE_OPEN`, `COMMON_INTERCEPTOR_FILE_CLOSE`, `GetInterceptorMetadata`, `DeleteInterceptorMetadata`, and `unpoison_file`.
- FD-related interceptors update logical descriptor state with `COMMON_INTERCEPTOR_FD_ACCESS`, `COMMON_INTERCEPTOR_FD_ACQUIRE`, and `COMMON_INTERCEPTOR_FD_RELEASE`.

Memory initialization patterns:

- String inputs are usually read through `internal_strlen(...) + 1` or bounded variants such as `internal_strnlen`.
- Struct outputs are marked with sanitizer layout constants such as `struct_regex_sz`, `struct_FTS_sz`, `struct_FTSENT_sz`, `struct_statvfs_sz`, `struct_statfs_sz`, `struct_ttyent_sz`, `struct_fstab_sz`, `struct_stack_t_sz`, and digest context sizes.
- Hash/digest update functions read input data and context, call the real function, then write the context or digest output.
- Reentrant database functions write the `result` pointer and then initialize either the result struct and scratch buffer or protocol entry graph through helper functions.
- `qsort`/`qsort_r` intentionally avoid requiring the full array to be initialized before sorting, but mark the whole array initialized afterward because libc implementations may move padding or temporary-buffer bytes into final elements.

## Dependencies

This chunk depends heavily on macro and helper definitions outside the line range:

- Interceptor framework macros: `INTERCEPTOR`, `REAL`, `WRAP`, `COMMON_INTERCEPTOR_ENTER`, `COMMON_INTERCEPT_FUNCTION`, `COMMON_INTERCEPT_FUNCTION_GLIBC_VER_MIN`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, `COMMON_INTERCEPTOR_BLOCK_REAL`, and `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED`.
- Internal libc/syscall helpers: `internal_strlen`, `internal_strnlen`, `internal_wcslen`, `internal_wcsnlen`, `internal_mmap`, `internal_munmap`, `internal_mprotect`, `internal_sysctl`, `internal_sysctlbyname`, and `internal_uname`.
- Range helpers from earlier chunks: `read_iovec`, `write_iovec`, `StrtolFixAndCheck`, `unpoison_file`, `MprotectMallocZones`, and file metadata helpers.
- Platform layout constants and sanitizer structs, including `__sanitizer_FILE`, `__sanitizer_iovec`, `__sanitizer_file_handle`, `__sanitizer_protoent`, `__sanitizer_netent`, `__sanitizer_regmatch`, `__sanitizer_cap_rights_t`, `__sanitizer_cdbr`, `__sanitizer_cdbw`, and `__sanitizer_servent`.
- Build-time feature macros such as `SANITIZER_INTERCEPT_*`, `SANITIZER_NETBSD`, `SANITIZER_LINUX`, `SANITIZER_INTERCEPT_QSORT_R`, and `SI_POSIX`.
- This chunk includes `sanitizer_common_interceptors_netbsd_compat.inc` immediately before the namespace declaration and initialization function.

## Risks and Edge Cases

- The chunk starts at line 7255 inside an already-open `SANITIZER_INTERCEPT_WCSLEN` block, so the opening preprocessor condition and function prologue for `wcslen` must be read from the previous chunk.
- Many output ranges depend on libc return contracts. Incorrect success checks can cause false positives, false negatives, or sanitizer reads from invalid pointers. Examples include `getgrouplist` checking `!res`, `regex` checking `!res`, and digest/file helpers relying on non-null returned buffers.
- Several bounded-string interceptors write `ret + 1` or `len + 1` bytes even for APIs whose return values can exceed destination capacity or report required length. The comments around `nvis`, `strnvis`, and related functions acknowledge interface-specific null-termination complications.
- `strlcpy` computes `size - 1` inside `Min(internal_strnlen(src, size), size - 1) + 1`; if `size` is zero, unsigned underflow is possible in the expression, though the enclosing macro or platform semantics may mitigate this outside the visible chunk.
- `name_to_handle_at` reads `handle_bytes` before the real call and later writes a variable-length handle. If the user-provided `struct file_handle` storage is malformed, the interceptor's modeling follows the struct's length field.
- `modctl_stat` writes to `iov->iov_base` using `Min(iov_len, iov->iov_len)` after the call but only reads the iovec struct before the call. The post-call `iov->iov_len` value is trusted for the bound.
- `cap_rights_is_valid` calls `REAL(cap_rights_is_valid(rights))`, which is syntactically unusual compared with the rest of the file's `REAL(name)(args)` pattern and may rely on macro behavior or be a latent typo.
- `INIT_PROCCTL` in `InitializeCommonInterceptors()` appears without a trailing semicolon before `INIT_UNAME;`. This is only valid if the macro expansion itself supplies sufficient syntax; otherwise it is a compile-time hazard visible in the chunk.
- `getservbyname_r` uses `COMMON_INTERCEPTOR_READ_STRING(ctx, name, internal_strlen(name));` without a null check for `name`, unlike many neighboring string interceptors.
- Callback wrappers for `funopen`, `funopen2`, `qsort`, `qsort_r`, and `bsearch` unpoison parameters but largely trust user callbacks. Bugs in callback memory contracts may be surfaced at callback time rather than at wrapper entry.
- `fts_open` contains an explicit TODO for handling the `compar` callback, so comparator memory behavior for FTS sorting is not modeled here.

## Unresolved Cross-Chunk References

- The precise semantics of `COMMON_INTERCEPTOR_*` macros, `REAL`, `WRAP`, `INIT_*`, and `INTERCEPTOR` are defined earlier or in included headers, not in this line range.
- The previous chunk contains the start of the `wcslen` interceptor and likely the `#if SANITIZER_INTERCEPT_WCSLEN` guard.
- All `INIT_*` names called in `InitializeCommonInterceptors()` before `INIT_WCSLEN` refer to interceptors defined in earlier chunks.
- `InitializeMemintrinsicInterceptors()` is declared here but implemented elsewhere.
- `sanitizer_common_interceptors_netbsd_compat.inc` is included but not expanded in this report; any interceptors or macros it contributes are cross-file dependencies.
- Sanitizer struct sizes and layout constants come from sanitizer platform headers and are essential for interpreting the read/write ranges but are not defined in this chunk.
- Internal syscall fallbacks and runtime state checks rely on sanitizer runtime initialization code outside this file.


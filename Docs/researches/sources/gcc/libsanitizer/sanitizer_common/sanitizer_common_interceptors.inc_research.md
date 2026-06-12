# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors.inc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_80124dfb9fc1_0001: lines 1-7254
- chunk_832d9489f3f1_0002: lines 7255-10719

## Synthesized Findings

### chunk_80124dfb9fc1_0001 lines 1-7254

# Chunk Research: chunk_80124dfb9fc1_0001

Source path: `sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors.inc`
Line range: 1-7254

## Scope

This chunk covers the first 7,254 lines of `sanitizer_common_interceptors.inc`, the shared C++ include that supplies common libc/POSIX interceptors for sanitizer runtimes such as ASan, TSan, and MSan. It starts with platform symbol remapping and default macro hooks, then defines hundreds of conditional interceptors for strings, memory, stdio, formatted I/O, process/time APIs, user/group databases, networking, filesystems, signals, locale/conversion, pthread attributes, dynamic loading, semaphores, TLS, xattrs, XDR, file streams, sockets, stat/utmp helpers, and related libc APIs.

The range ends at line 7254 on the opening line of the `wcslen` interceptor block. The body of `wcslen` and any later interceptors/initialization logic are outside this chunk.

## APIs and Entry Points

- Required embedding macros are declared by contract in the file header: `COMMON_INTERCEPTOR_ENTER`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, fd/dir acquire/release hooks, thread-name hooks, `COMMON_INTERCEPTOR_DLOPEN`, `COMMON_INTERCEPTOR_ON_EXIT`, mmap/munmap/string/error hooks, and related tool-specific hooks.
- Default no-op or fallback implementations are supplied for optional hooks: `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, `COMMON_INTERCEPTOR_UNPOISON_PARAM`, `COMMON_INTERCEPTOR_FD_ACCESS`, `COMMON_INTERCEPTOR_HANDLE_RECVMSG`, file open/close hooks, library load/unload hooks, TLS range lookup, acquire/release, user-callback bracketing, mmap/munmap, string-copy, `strndup`, and strerror handling.
- Weak hook APIs are optionally declared for selected libc functions when `SANITIZER_INTERCEPTOR_HOOKS` is enabled, including hooks for `strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`, `strstr`, `strcasestr`, `memmem`, and `memcmp`.
- Platform aliasing adjusts intercepted symbol names for FreeBSD, NetBSD, glibc no-long-double SPARC32 symbols, and musl 32-bit time64 symbols.
- Metadata helpers in this chunk include `FileMetadata`, `CommonInterceptorMetadata`, `MetadataHashMap`, `SetInterceptorMetadata`, `GetInterceptorMetadata`, and `DeleteInterceptorMetadata`, used mainly for `open_memstream`/`open_wmemstream` stream state.
- Helper routines covered here include iovec readers/writers, tm/passwd/group/mntent/hostent/glob unpoisoners, stat/string conversion helpers, message-header readers/writers, `unpoison_file`, XDR callback wrappers, `fopencookie` callback wrappers, pthread-attribute getter generator macros, and TLS dynamic-thread-local-storage handling.
- Conditional `INIT_*` macros are defined beside each interceptor group. These are not invoked in this chunk but are intended to be collected by the later common-interceptor initialization routine outside this line range.

## Interceptor Groups

- String and memory APIs: `strlen`, `strnlen`, `strndup`, `__strndup`, `textdomain`, `strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`, `strstr`, `strcasestr`, `strtok`, `memmem`, `strchr`, `strchrnul`, `strrchr`, `strspn`, `strcspn`, `strpbrk`, `memcmp`, `bcmp`, `memchr`, and `memrchr`.
- Floating-point split/output APIs: `frexp`, `frexpf`, `frexpl`, `modf`, `modff`, `modfl`, `sincos*`, `remquo*`, and `lgamma*`.
- Basic I/O APIs: `read`, `fread`, `pread`, `pread64`, `readv`, `preadv`, `preadv64`, `write`, `fwrite`, `pwrite`, `pwrite64`, `writev`, `pwritev`, `pwritev64`, `fgets`, `fputs`, `puts`, `getline`, `getdelim`, and `__getdelim`.
- Time and clock APIs: `time`, `localtime`, `localtime_r`, `gmtime`, `gmtime_r`, `ctime`, `ctime_r`, `asctime`, `asctime_r`, `mktime`, `strptime`, `clock_getres`, `clock_gettime`, `clock_settime`, CPU clock id lookups, POSIX timers, itimers, `timespec_get`, timerfd APIs, `times`, and `ftime`.
- Formatted I/O APIs: scanf families, ISO C99/C23 scanf names, printf families, checked printf variants, locale-specific printf variants, ISO C99 printf names, `asprintf`, `vasprintf`, and `setproctitle`.
- Process and control APIs: `prctl`, `posix_spawn`, `posix_spawnp`, wait APIs, `ptrace`, `_exit`, process vm read/write, `mincore`, `mlock`/`munlock`/`mlockall`/`munlockall`, and `mcheck`/`mprobe` no-op interceptors.
- User/group/name-service APIs: passwd/group lookup families, reentrant variants, enumeration setup/teardown, getgroups, initgroups, getmntent variants, getut/getutx families, and getloadavg.
- Networking APIs: `inet_ntop`, `inet_pton`, `inet_aton`, `getaddrinfo`, `getnameinfo`, `getsockname`, `gethostby*` variants, `getsockopt`, `accept`, `accept4`, `paccept`, `recvmsg`, `recvmmsg`, `sendmsg`, `sendmmsg`, `recv`, `recvfrom`, `send`, `sendto`, `getpeername`, eventfd read/write, Ethernet address helpers, interface-name/index helpers, and `getifaddrs`.
- Filesystem/path APIs: `glob`, `glob64`, base64 and DNS compression helpers, directory read/scandir APIs, `getcwd`, `get_current_dir_name`, `realpath`, `canonicalize_file_name`, `confstr`, statfs/statvfs families, xattr list/get families, stat/lstat and glibc `__xstat`/`__lxstat` families, tmp/tty/pts/ctermid path helpers, file open helpers, memstream/fmemopen, obstack, fflush/fclose, dlopen/dlclose, and getpass.
- Locale/conversion APIs: `setlocale`, ctype array unpoisoning on NetBSD, `strtoimax`/`strtoumax` and C23 variants, multibyte/wide conversion APIs, `iconv`, and error-string APIs.
- Signal and polling APIs: `poll`, `ppoll`, `wordexp`, `sigwait`, `sigwaitinfo`, `sigtimedwait`, sigset construction/logic APIs, `sigpending`, `sigprocmask`, and `pthread_sigmask`.
- Thread/synchronization APIs: pthread scheduling and affinity getters, pthread object-attribute getters, pthread name get/set, pthread cancellation setters, semaphore APIs, TLS resolver interception, and `__libc_thr_setcancelstate` aliasing.
- Serialization/custom stream APIs: XDR primitive/string/bytes interceptors, XDR record callback wrapping and cleanup, libio internals, `fopencookie`, and custom callback wrappers.

## Control Flow

- The file is not a standalone translation unit. It is included by sanitizer-specific interceptor files after the including tool defines the core `COMMON_INTERCEPTOR_*` behavior.
- Each interceptor generally follows the same pattern:
  1. Enter through `COMMON_INTERCEPTOR_ENTER` or `COMMON_INTERCEPTOR_ENTER_NOIGNORE` to build tool-specific context and suppress recursive interception as needed.
  2. Validate or mark input memory with `COMMON_INTERCEPTOR_READ_RANGE`/`READ_STRING`.
  3. Call the underlying libc symbol through `REAL(...)`, `WRAP(...)`, or `COMMON_INTERCEPTOR_BLOCK_REAL(...)`.
  4. Mark output memory initialized/written with `COMMON_INTERCEPTOR_WRITE_RANGE` or `COMMON_INTERCEPTOR_INITIALIZE_RANGE`.
  5. Emit sanitizer synchronization or fd/library/thread-name side effects, then return the real result.
- Several string and memory interceptors intentionally implement part of libc semantics themselves. Examples include manual byte loops for `strcmp`, `strncmp`, case-insensitive comparisons, and short-circuiting `memcmp`/`bcmp` behavior when `strict_memcmp` is disabled.
- Some interceptors have early bootstrap fallbacks when `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED` is true, calling internal sanitizer helpers instead of `REAL(...)` for APIs that may be used before interceptor initialization.
- Blocking operations such as `read`, `write`, `wait`, `recv`, `send`, semaphore wait, polling, eventfd, and process vm APIs use `COMMON_INTERCEPTOR_BLOCK_REAL` so sanitizer runtimes can model blocking or release/reacquire runtime state.
- Callback-heavy APIs wrap user callbacks to unpoison arguments before control returns to user code. This occurs for `glob` alternate directory functions, `scandir` filters/comparators, XDR record callbacks, `fopencookie` I/O callbacks, and related stream APIs.
- Dynamic library loading uses `COMMON_INTERCEPTOR_ENTER_NOIGNORE`, invalidates the symbolizer module list after `dlopen`/`dlclose`, and calls library-loaded/unloaded hooks. A static-ASan test-only path can replace a filename matching the main program with `RTLD_DEFAULT`.
- File-stream state uses metadata only for memstream APIs: `open_memstream`/`open_wmemstream` store output pointer/size locations in the metadata map, then `fflush`/`fclose` use that metadata to initialize the produced buffer.
- The chunk defines many `INIT_*` macros but does not show the final `InitializeCommonInterceptors()` body. Initialization order and global storage construction for all groups are cross-chunk concerns.

## State and Side Effects

- Global/static state introduced or used in this chunk includes `interceptor_metadata_map`, thread-local glob/scandir callback pointers, `pglob_copy`, XDR record wrapper map state, pthread/qsort/scandir callback state, and small atomics such as the one-time `mlock` warning flag.
- Tool-visible memory state is the dominant side effect: interceptors mark user-supplied buffers as read before libc consumes them, and mark libc output buffers/returned static storage as initialized after success.
- fd and synchronization state is reported through hooks:
  - Reads/receives call fd access and acquire hooks on successful input.
  - Writes/sends call fd access and release hooks before/around output.
  - Accept-like calls report accepted sockets via `COMMON_INTERCEPTOR_FD_SOCKET_ACCEPT`.
  - Semaphores call acquire/release hooks around successful wait/post paths.
- Thread naming side effects are reported for `prctl(PR_SET_NAME)` and `pthread_setname_np`; name output buffers are marked on `PR_GET_NAME`, `pthread_getname_np`, `ttyname_r`, `ptsname_r`, and similar calls.
- Symbolizer state is explicitly invalidated after dynamic library load/unload.
- Some interceptors allocate sanitizer-internal wrapper state with `InternalAlloc` and free it later, notably XDR record wrappers and `fopencookie` wrappers.
- Several wrappers intentionally copy from a scratch/local buffer into potentially user-provided output only after checking the result, including `timespec_get`, `wcrtomb`, `wctomb`, and `backtrace`.

## Dependencies

- Internal sanitizer headers and APIs: `interception/interception.h`, `sanitizer_addrhashmap.h`, `sanitizer_dl.h`, `sanitizer_errno.h`, `sanitizer_placement_new.h`, `sanitizer_platform_interceptors.h`, `sanitizer_platform_limits_posix.h`, `sanitizer_symbolizer.h`, `sanitizer_tls_get_addr.h`, internal string/memory helpers, allocator helpers, atomics, `DTLS_on_tls_get_addr`, and `Symbolizer::GetOrInit()`.
- Generated/adjacent interceptor includes: `sanitizer_common_interceptors_format.inc`, `sanitizer_common_interceptors_ioctl.inc`, and `sanitizer_interceptors_ioctl_netbsd.inc`.
- Platform-limit types and constants: many `__sanitizer_*` structs and size constants, `struct_timespec_sz`, `struct_stat*_sz`, `struct_sockaddr_sz`, `siginfo_t_sz`, `mbstate_t_sz`, ptrace request constants, glob flags, semaphore types, XDR operation constants, xattr APIs, and OS-specific symbol names.
- Libc/POSIX APIs: the intercepted functions themselves, plus malloc/free/memset wrappers, dlsym/dlopen semantics, pthread APIs, NSS/user/group databases, resolver/network APIs, XDR/libio APIs, and platform-specific variants.
- Architecture/platform conditionals: NetBSD versioned symbols and ctype arrays, FreeBSD symbol aliases, musl time64 redirects, glibc symbol-version fallbacks, AArch64 PAC/BTI handling for `prctl`, PowerPC `__tls_get_addr_opt`, and s390 TLS-offset assembly.

## Risks and Edge Cases

- This include is macro-driven and highly platform-conditional. Changing a shared helper or default hook can alter sanitizer behavior across many tools and operating systems.
- Many comments repeat a known ASan risk: calling real libc may write to freed memory and corrupt ASan metadata before the interceptor can mark/check the target. This is especially visible for output-buffer APIs.
- Some wrappers intentionally avoid full validation because libc inputs can contain padding or partial initialization, such as sockaddr fields, `itimerval` padding, `sendto` destination addresses, or struct-specific conversions.
- `recvfrom` reads `*addrlen` when `srcaddr` is non-null without independently checking `addrlen`; correct libc contracts usually require it, but the local check is not explicit in this chunk.
- Callback wrappers store callback state in thread-local globals or heap wrappers. Incorrect nesting, unusual reentrancy, or missing cleanup in later paths can produce stale callback state or leaks.
- The XDR record `xdr_destroy` interceptor assumes a wrapper-map entry exists for `xdr->x_private`; if non-wrapped XDR objects are destroyed through this path, map assumptions become important.
- `sem_init` deliberately zeroes the entire `sem_t` via `REAL(memset)` to work around old glibc behavior. That is a compatibility workaround with observable memory effects before the real call.
- The `mlock` family is stubbed to return success with a one-time warning when enabled, changing kernel locking semantics to avoid Linux deadlock risk.
- `mcheck`, `mcheck_pedantic`, and `mprobe` are stubbed to return success/zero rather than delegating to libc, which suppresses those allocator-checking semantics under sanitizer runtimes.
- Several static or returned-storage APIs use `INITIALIZE_RANGE` rather than `WRITE_RANGE` to avoid false races or because the storage is owned by libc. Tool-specific meanings of those macros affect race/memory reports.
- The chunk ends mid-`wcslen`; any interpretation of wide-string coverage is incomplete until the next chunk is read.

## Unresolved Cross-Chunk References

- The body of `wcslen` and all later wide-character/string interceptors continue after line 7254.
- The final `InitializeCommonInterceptors()` function that expands the many `INIT_*` macros is outside this chunk, so registration order and any required metadata-map construction must be confirmed later.
- `interceptor_metadata_map` is declared here, but its placement-new initialization is expected later in the file.
- Some helper functions and macros are referenced but defined outside this chunk or in included files: `COMMON_INTERCEPT_FUNCTION*`, `INTERCEPTOR`, `REAL`, `WRAP`, `COMMON_INTERCEPTOR_BLOCK_REAL`, ioctl decoding helpers, scanf/printf format analyzers, `ptrace_data_arg`, `__sanitizer_in_addr_sz`, and many platform constants.
- Any final merged per-file assessment should combine this report with later chunks covering the rest of `sanitizer_common_interceptors.inc`, especially initialization, remaining wchar/locale/process APIs, and end-of-file platform cleanup.


### chunk_832d9489f3f1_0002 lines 7255-10719

# Chunk Research: chunk_832d9489f3f1_0002

Source path: `sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors.inc`
Line range: 7255-10719

## Scope

This chunk is the final large section of `sanitizer_common_interceptors.inc`. It starts inside the `SANITIZER_INTERCEPT_WCSLEN` block, after the `wcslen` interceptor declaration has already opened, and runs through the end of `InitializeCommonInterceptors()`.

The code is a platform-gated collection of sanitizer common interceptors for libc, BSD, NetBSD, FreeBSD, Linux, and POSIX-ish APIs. Each block follows the same core pattern: enter the interceptor, mark user inputs as read, call the real libc/runtime function, mark outputs as initialized/written, sometimes adjust file-descriptor or FILE metadata, then expose an `INIT_*` macro that registers the interceptor in the global initializer. The final initializer also includes `sanitizer_common_interceptors_netbsd_compat.inc`, declares `InitializeMemintrinsicInterceptors()`, creates POSIX metadata storage, and invokes both earlier-chunk and current-chunk `INIT_*` macros.

## APIs

- Wide-character/string transform APIs: `wcslen`, `wcsnlen`, `wcscat`, `wcsncat`, `wcsdup`, `strxfrm`, `strxfrm_l`, `__strxfrm_l`, `wcsxfrm`, `wcsxfrm_l`, and `__wcsxfrm_l`. These use `internal_wcslen`, `internal_wcsnlen`, `internal_strlen`, and the shared `STRXFRM_INTERCEPTOR_IMPL` macro to model read/write ranges.
- Account, identity, access, group, and link APIs: `acct`, `user_from_uid`, `uid_from_user`, `group_from_gid`, `gid_from_group`, `access`, `faccessat`, `getgrouplist`, `getgroupmembership`, `readlink`, `readlinkat`, `name_to_handle_at`, and `open_by_handle_at`.
- String, memory mapping, device, tty, protocol, network, mount, and buffer APIs: `strlcpy`, `strlcat`, `mmap`, `munmap`, `mprotect`, `mmap64`, `devname`, `devname_r`, `fgetln`, `strmode`, `getttyent`, `getttynam`, `setttyentpath`, `getprotoent`, `getprotobyname`, `getprotobynumber`, their `_r` variants, `getnetent`, `getnetbyname`, `getnetbyaddr`, `getmntinfo`, `mi_vector_hash`, `setvbuf`, `setbuf`, `setbuffer`, `setlinebuf`, and `getvfsstat`.
- Regex, filesystem traversal, sysctl, module, conversion, Capsicum, and checksum APIs: `regcomp`, `regexec`, `regerror`, `regfree`, `regnsub`, `regasub`, `fts_open`, `fts_read`, `fts_children`, `fts_set`, `fts_close`, `sysctl`, `sysctlbyname`, `sysctlnametomib`, `asysctl`, `asysctlbyname`, `sysctlgetmibinfo`, `nl_langinfo`, `modctl`, `strtonum`, `fparseln`, `statvfs1`, `fstatvfs1`, `strtoi`, `strtou`, Capsicum rights/ioctl calls, `SHA1*`, `MD4*`, `RMD160*`, and `MD2*`.
- BSD visibility, CDB, fstab, random, process-pipe, callback-backed FILE, device-name, shell-list, and StringList APIs: `vis`, `nvis`, `strvis*`, `svis`, `snvis`, `unvis`, `strunvis*`, `cdbr_*`, `cdbw_*`, `getfsent`, `getfsspec`, `getfsfile`, `arc4random_buf`, `arc4random_addrandom`, `popen`, `popenve`, `pclose`, `funopen`, `funopen2`, `fdevname`, `fdevname_r`, `getusershell`, `sl_init`, `sl_add`, `sl_find`, and `sl_free`.
- Random, sort/search, signal, process, system identity, argp, CPU affinity, vector I/O, freadlink, and service database APIs: `getrandom`, `getentropy`, `qsort_r`, `qsort`, `bsearch`, `sigaltstack`, `procctl`, `uname`, `__xuname`, `argp_parse`, `cpuset_getaffinity`, `preadv2`, `pwritev2`, `freadlink`, `getservent_r`, `getservbyname_r`, and `getservbyport_r`.
- Initializer API: `InitializeCommonInterceptors()` is the registration hub. It constructs `interceptor_metadata_map` under `SI_POSIX`, calls `__sanitizer::InitializeMemintrinsicInterceptors()`, then expands all `INIT_*` macros from both earlier chunks and this chunk.

## Control Flow

Most interceptors have a straight-line wrapper flow: `COMMON_INTERCEPTOR_ENTER`, optional input range checks, `REAL(...)` invocation or a blocking-real variant, optional output poisoning/unpoisoning annotations, and return of the real result. Registration is controlled by `SANITIZER_INTERCEPT_*` feature macros; disabled blocks define empty `INIT_*` macros so `InitializeCommonInterceptors()` can unconditionally call them.

String and wide-string wrappers compute lengths before calling the real function when they need to annotate both source and destination buffers. `strlcat` reuses `WRAP(strlcpy)` on `dst + len` after checking the existing destination prefix. The transform wrappers use `res < len` to decide whether the destination contains a complete initialized result.

Memory mapping wrappers have early-runtime bypasses. `mmap`, `munmap`, `mprotect`, `mmap64`, `sysctl`, `sysctlbyname`, and Linux `uname` can call internal implementations when `COMMON_INTERCEPTOR_NOTHING_IS_INITIALIZED` is true. `mmap` and `mmap64` also report write-execute mappings through `ReportMmapWriteExec`, while `mprotect` adjusts malloc-zone protection before calling the real function.

Network/database-style wrappers recursively annotate returned aggregate structures and strings. `write_protoent()` walks `p_aliases`; `getnet*` blocks repeat the same alias-array handling inline. Reentrant protocol and service wrappers mark the result pointer first, then annotate either the returned struct and backing buffer or the nested protocol-entry fields.

FILE and descriptor wrappers maintain sanitizer-side state. `setvbuf`/`setbuf`/`setbuffer` mark user buffers and unpoison the `FILE`; `popen` and `popenve` call `COMMON_INTERCEPTOR_FILE_OPEN`; `pclose` calls `COMMON_INTERCEPTOR_FILE_CLOSE`, then uses `GetInterceptorMetadata()` and `DeleteInterceptorMetadata()` to initialize tracked file buffers after close. `preadv2`, `pwritev2`, `freadlink`, `fdevname`, `fstatvfs1`, and `cdbw_output` emit FD access/acquire/release hooks.

Callback-heavy wrappers add adapter state. `funopen` and `funopen2` allocate wrapped cookie records with `InternalAlloc`, install trampoline callbacks that unpoison callback parameters, dispatch to the original callback and cookie, and free the wrapper in the close trampoline. `qsort_r` and `qsort` wrap comparators so comparator arguments are initialized before user callbacks run; the non-`qsort_r` path stores comparator and element size in `THREADLOCAL` state and handles recursive/interposable qsort implementations. `bsearch` passes a parameter struct as the key to a wrapped comparator.

The final `InitializeCommonInterceptors()` is ordered registration, not runtime API behavior. It first registers memory intrinsics, then expands a long list of `INIT_*` macros. The list includes many macros defined in earlier chunks, then this chunk's tail macros, and finally `INIT___PRINTF_CHK` plus service reentrant interceptors. The call `INIT_PROCCTL` lacks a trailing semicolon at the call site, relying on the macro body to supply one.

## State

- Conditional compilation state is dominated by `SANITIZER_INTERCEPT_*`, `SANITIZER_NETBSD`, `SANITIZER_LINUX`, and `SI_POSIX`. These macros choose which wrappers exist, which registration macros expand, and a few ABI-specific details such as `devname_r` return semantics and `getmntinfo` structure size.
- Sanitizer metadata state includes `interceptor_metadata_map`, `MetadataHashMap`, `FileMetadata`, and file-descriptor/FILE hooks. This chunk creates the metadata map storage in `InitializeCommonInterceptors()` and later relies on it for `pclose`.
- The range depends on many sanitizer ABI-size constants: `struct_ttyent_sz`, `struct_statvfs_sz`, `struct_statfs_sz`, `struct_regex_sz`, `struct_regmatch_sz`, `struct_FTS_sz`, `struct_FTSENT_sz`, digest context sizes and return lengths, `struct_fstab_sz`, `struct_stack_t_sz`, `struct_procctl_reaper_*_sz`, `struct_utsname_sz`, `fpos_t_sz`, and `__sanitizer_bufsiz`.
- Callback wrapper state appears in `WrappedFunopenCookie`, `WrappedFunopen2Cookie`, `qsort_r_compar_params`, `bsearch_compar_params`, and thread-local `qsort_compar`/`qsort_size`.
- Output-buffer state is often length-dependent: `name_to_handle_at` reads and then rewrites `handle_bytes`; sysctl wrappers read `oldlenp` before the call and use the post-call length for writes; `getmntinfo`, `getvfsstat`, CDB readers, and service/protocol reentrant functions use returned counts or length pointers to mark backing storage.

## Dependencies

- Interceptor framework macros and hooks defined outside this chunk: `INTERCEPTOR`, `REAL`, `WRAP`, `COMMON_INTERCEPTOR_ENTER`, `COMMON_INTERCEPTOR_READ_RANGE`, `COMMON_INTERCEPTOR_WRITE_RANGE`, `COMMON_INTERCEPTOR_READ_STRING`, `COMMON_INTERCEPTOR_COPY_STRING`, `COMMON_INTERCEPTOR_BLOCK_REAL`, `COMMON_INTERCEPTOR_FD_ACCESS`, `COMMON_INTERCEPTOR_FD_ACQUIRE`, `COMMON_INTERCEPTOR_FD_RELEASE`, `COMMON_INTERCEPTOR_FILE_OPEN`, `COMMON_INTERCEPTOR_FILE_CLOSE`, `COMMON_INTERCEPTOR_INITIALIZE_RANGE`, `COMMON_INTERCEPTOR_UNPOISON_PARAM`, and `COMMON_INTERCEPT_FUNCTION*`.
- Internal libc/runtime helpers: `internal_strlen`, `internal_strnlen`, `internal_wcslen`, `internal_wcsnlen`, `internal_mmap`, `internal_munmap`, `internal_mprotect`, `internal_sysctl`, `internal_sysctlbyname`, `internal_uname`, `Min`, `CHECK_NE`, `CHECK_EQ`, `InternalAlloc`, and `InternalFree`.
- Shared helpers from earlier chunks in the same file: `StrtolFixAndCheck`, `write_iovec`, `read_iovec`, `unpoison_file`, `MprotectMallocZones`, `ReportMmapWriteExec`, `GetInterceptorMetadata`, and `DeleteInterceptorMetadata`.
- Sanitizer platform type shims: `__sanitizer_FILE`, `__sanitizer_iovec`, `__sanitizer_file_handle`, `__sanitizer_protoent`, `__sanitizer_netent`, `__sanitizer_servent`, `__sanitizer_cap_rights_t`, `__sanitizer_cap_rights`, `__sanitizer_cdbr`, `__sanitizer_cdbw`, `__sanitizer_cpuset_t`, and module/Capsicum/StringList structs.
- External include dependency: line 10390 includes `sanitizer_common_interceptors_netbsd_compat.inc` before the final namespace declaration and initializer.
- Platform libc APIs must exist with the expected ABI when their `SANITIZER_INTERCEPT_*` macro is enabled. Several wrappers are clearly BSD/NetBSD/FreeBSD-specific (`funopen`, `funopen2`, `vis`, `cdb`, Capsicum, `procctl`, `__xuname`, `freadlink`) while others are Linux/POSIX-facing (`getrandom`, `preadv2`, `pwritev2`, `name_to_handle_at`).

## Risks

- The chunk begins in the middle of a conditional block. The opening `#if SANITIZER_INTERCEPT_WCSLEN` and the `INTERCEPTOR(..., wcslen, ...)` signature are outside this line range, so the first visible lines cannot be compiled or understood in isolation.
- Several wrappers assume non-null arguments after only partial checks. Examples include `readlink`/`readlinkat` reading `path` without a null guard, `name_to_handle_at` casting `handle` before checking it, and `getservbyname_r` calling `internal_strlen(name)` without checking `name`.
- Some wrappers mark outputs based on library-returned strings or lengths that may not be bounded by the caller's buffer size. `strlcpy` calls `internal_strlen(dst)` after the real call, `strnvis` and related `vis` wrappers may mark `ret + 1` even when the interface permits no terminator, and sysctl/CDB/service wrappers trust returned length pointers.
- Comparator preflight in `qsort`/`qsort_r` deliberately calls the user comparator on adjacent array elements before invoking the real sort. That detects memory issues early but can change observable behavior if comparators have side effects.
- `funopen` and `funopen2` allocate wrapper cookies before calling the real function. If `REAL(funopen*)` fails and does not later invoke the close callback, this chunk does not visibly free the allocated wrapper.
- The `procctl` interceptor reads `(void *)data` for many command cases without a null check. It also leaves `reapsz` set only through the enumerated switch cases, relying on the surrounding command range to be exhaustive.
- `cap_rights_is_valid` uses `REAL(cap_rights_is_valid(rights))`, unlike the normal `REAL(function)(args)` pattern. This may be intentional macro syntax in this codebase, but it is unusual and should be checked against the `REAL` macro definition before modifying.
- Initializer correctness depends on every earlier and current `INIT_*` macro expanding to valid syntax. The visible `INIT_PROCCTL` call lacks a semicolon, so its macro definition must keep the trailing `COMMON_INTERCEPT_FUNCTION(procctl)` behavior compatible with the adjacent `INIT_UNAME;`.
- Many structure-size constants and shim structs must match the target libc ABI exactly. Wrong sizes would cause false negatives, false positives, or out-of-bounds annotations in returned libc structures.

## Unresolved Cross-Chunk References

- The opening of `SANITIZER_INTERCEPT_WCSLEN` and the `wcslen` function signature are immediately before this chunk.
- Most common helpers and macro definitions are earlier in the same file or included headers: the interceptor framework, `STRTO*` fixup helpers, iovec readers/writers, FILE metadata helpers, mmap helpers, and FD hooks are only consumed here.
- A large part of `InitializeCommonInterceptors()` refers to `INIT_*` macros defined before line 7255, including string/memory, stdio, process, socket, pthread, stat, locale, scanf/printf, xattr, TLS, semaphore, and many other interceptors. This chunk is the registration join point but not the definitions for those earlier APIs.
- `INIT_TTYENTPATH` is defined in this chunk but is not visibly invoked in `InitializeCommonInterceptors()` in this line range; whether it is intentionally unused or registered through a compatibility include is not resolved here.
- The included `sanitizer_common_interceptors_netbsd_compat.inc` may define additional compatibility interceptors or initialization dependencies, but its contents are outside the requested source range.
- The file continues no further after line 10719, so any missing semicolon, macro expansion issue, or initializer registration omission must be resolved by macro definitions and included headers rather than later code in this file.


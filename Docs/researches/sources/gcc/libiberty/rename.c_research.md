# Research: sources/gcc/libiberty/rename.c

## Purpose
This file provides a fallback `rename` implementation for environments that lack a suitable native one. Its documented contract is to rename `old` to `new`, removing `new` first if it already exists ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:6), [rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:25)).

## Important APIs/Data Structures
There is exactly one API: `int rename (const char *zfrom, const char *zto)`. It does not define any local structs, helper functions, or persistent state; the implementation relies entirely on the process-global `errno` plus the host `link` and `unlink` syscalls ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:19), [rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:25)).

## Control Flow
The function first attempts `link(zfrom, zto)`. If that succeeds, it finishes by unlinking the original path, effectively turning a hard-link creation into a rename-like move ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:27), [rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:35)). If the initial link fails for any reason other than `EEXIST`, it returns `-1` immediately. If the failure is `EEXIST`, it tries to remove `zto`, retries the link, and returns `-1` if either step fails; otherwise it unlinks `zfrom` and returns that final result ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:28), [rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:31)).

## Dependencies
The file depends on `ansidecl.h`, optional `config.h`, `<errno.h>`, and `<unistd.h>` when available. The implementation specifically requires POSIX-style `link` and `unlink`, and it assumes `errno` will be set to `EEXIST` when the target path already exists ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:15), [rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:19), [rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:20)).

## Integration Points
This is a compatibility shim intended to drop into libiberty builds where the platform C library does not provide a usable `rename`. Code elsewhere can call `rename` as if it were standard, but the behavior here is implemented in terms of filesystem hard-link semantics rather than an atomic kernel rename primitive ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:1), [rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:27)).

## Risks
The implementation is not a full semantic replacement for a native `rename(2)`. It depends on hard links, so it can fail across filesystems, on directories, or on filesystems that forbid linking in cases where a native rename might behave differently ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:27)). It is also non-atomic in the `EEXIST` path because it explicitly unlinks the target before recreating it, creating a window where `zto` does not exist and another actor could interfere ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:31)). A further edge case is partial success: if linking succeeds but the final `unlink(zfrom)` fails, the function returns failure after having created `zto`, leaving both names present ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:35)).

## Test/Build Signals
There are no tests or build rules in this file. The strongest signal is the narrow, easily inspectable implementation and its doc comment describing the intended overwrite behavior ([rename.c](/home/sansha-2/Github/learn_compiler/sources/gcc/libiberty/rename.c:6)). From a validation standpoint, the obvious scenarios are success on a same-filesystem regular file, overwrite of an existing target, and failure propagation from `link`/`unlink`; none of those checks are embedded here.

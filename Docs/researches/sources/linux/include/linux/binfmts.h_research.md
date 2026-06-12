# Research: sources/linux/include/linux/binfmts.h

## Purpose
This header defines the kernel binary-format loader interface used by `execve`, script/misc handlers, ELF and other binary loaders, and coredump support.

## Important APIs/Data Structures
`struct linux_binprm` stores exec loading state: argument pages or VMA, target `mm`, files, credentials, flags, argument counts, filenames, interpreter data, stack rlimit, and initial header buffer. `struct linux_binfmt` defines loader callbacks `load_binary` and optional `core_dump`. Registration APIs include `register_binfmt()`, `insert_binfmt()`, and `unregister_binfmt()`. Exec helpers include `begin_new_exec()`, `setup_new_exec()`, `finalize_exec()`, `setup_arg_pages()`, `transfer_args_to_stack()`, `bprm_change_interp()`, `copy_string_kernel()`, `set_binfmt()`, `read_code()`, and `kernel_execve()`.

## Control Flow
Binary-format modules register loaders. During exec, the kernel fills `linux_binprm`, probes loaders, may change interpreter state, commits new credentials/mm, sets up stack arguments, and finalizes the new executable. Coredump paths call the registered dump callback when configured.

## Dependencies
It depends on scheduler, unistd, arch exec definitions, UAPI binfmt constants, files, credentials, memory management, and optional coredump/binfmt_misc configuration.

## Integration Points
ELF, script, misc, flat/a.out-style loaders, LSM exec hooks, proc name handling, coredumps, and kernel-initiated exec use this interface.

## Risks
Risks include returning errors after `point_of_no_return`, mishandling credentials or secureexec, stack limit mistakes, interpreter recursion, and unsafe filename/fdpath lifetime assumptions.

## Test/Build Signals
Signals include successful exec of native binaries and scripts, binfmt_misc registration, coredump generation when enabled, LSM exec behavior, and architecture stack setup tests.

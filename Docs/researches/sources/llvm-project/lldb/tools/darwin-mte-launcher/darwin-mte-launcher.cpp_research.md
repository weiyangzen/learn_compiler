# Research: sources/llvm-project/lldb/tools/darwin-mte-launcher/darwin-mte-launcher.cpp

## Purpose

`darwin-mte-launcher.cpp` launches a target process with Darwin memory-tagging transition shims enabled and adjusts environment variables so tagged-memory execution works with Python and sanitizer allocation tracing.

## Important APIs and Data Structures

- `get_extended_env` copies `envp` and appends `PYTHONMALLOC=malloc` and `SanitizersAllocationTraces=tagged`.
- `main` uses `posix_spawnattr_init`, `dlsym`, `posix_spawn`, and `waitpid`.
- The private function symbol `posix_spawnattr_set_use_sec_transition_shims_np` is discovered dynamically.
- `llvm::WithColor::error()` emits user-facing diagnostics.

## Control Flow

`main` treats `argv[1]` as the program to launch and passes the remaining arguments as the new process argv. It initializes spawn attributes, looks up the private memory-tagging spawn-attribute function with `dlsym`, calls it, builds an extended environment, and spawns the child. It waits for the child with `waitpid` and returns the child's exit status.

## Dependencies

The file depends on Darwin/POSIX spawn APIs, dynamic symbol lookup through `dlfcn.h`, LLVM Support diagnostics, and OS availability of `posix_spawnattr_set_use_sec_transition_shims_np`.

## Integration Points

The tool is built by the MTE-gated CMake file and is used by LLDB MTE launch/test workflows. The environment changes integrate with Python and sanitizer behavior, avoiding Python `pymalloc` crashes under MTE and enabling tagged allocation traces.

## Risks

The code assumes at least one target argument and reads `argv[1]` without an argc check. It returns `WEXITSTATUS(status)` without checking whether the child exited normally, so signaled exits may be misreported. Runtime availability of the private spawn attribute is mandatory, and failure produces a launcher error rather than a fallback launch.

## Test and Build Signals

Signals include successful launch of a simple target with the extended environment, clear diagnostic when the private spawn symbol is absent, propagation of child exit status for normal exits, and MTE tests passing without Python allocator crashes.

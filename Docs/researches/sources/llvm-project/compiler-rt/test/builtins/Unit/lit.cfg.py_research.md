# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/lit.cfg.py

## Purpose
`lit.cfg.py` configures the compiler-rt builtins unit test suite for LLVM lit. It defines how `%clang_builtins`, `%clangxx_builtins`, `%librt`, CRT object substitutions, feature flags, suffixes, and platform-specific linker options are assembled before individual tests run.

## Important APIs/Data Structures
- `get_required_attr(config, attr_name)` enforces required site configuration values and reports a fatal lit error if they are missing.
- `get_library_path(file)` and `get_libgcc_file_name()` query the configured Clang driver for runtime object/library paths.
- Key lit variables include `config.name`, `config.test_source_root`, `config.substitutions`, `config.available_features`, and `config.suffixes`.
- `build_invocation(compile_flags)` produces the command fragment used by `%clang`, `%clangxx`, `%clang_builtins`, and `%clangxx_builtins`.

## Control Flow
The file first selects internal versus external shell execution, then validates required config attributes. It computes `%librt` differently for MSVC, Darwin, Windows, Haiku, and generic Unix-like targets. When `builtins_test_crt` is enabled, it adds CRT object and libc/libgcc/libstdc++ substitutions. It then builds target C/C++ flag lists, registers complex/int128/native-run features, adds source-derived features, and validates duplicate or empty feature names.

## Dependencies
Imports are `os`, `platform`, `shlex`, `subprocess`, and `lit.formats`. Runtime behavior depends on site-provided lit variables such as `config.clang`, `config.target_cflags`, `config.compiler_rt_libdir`, `config.target_os`, `config.target_arch`, and `config.builtins_lit_source_features`.

## Integration Points
Every listed `// RUN:` line using `%clang_builtins`, `%clangxx_builtins`, `%librt`, `%run`, or feature requirements depends on this configuration. The `c99-complex`, `int128`, `crt`, and source feature registration drives whether specific builtin tests are selected or skipped.

## Risks
Incorrect platform linker flags can make otherwise valid unit tests fail to link. Feature generation is strict: missing, empty, or duplicate `builtins_lit_source_features` values trigger fatal configuration errors. Path rewriting for Windows external shell mode is necessary; regressions there can break only Windows lit runs.

## Test/Build Signals
- Configures test suffixes as `.c` and `.cpp`.
- Adds `native-run` when no emulator is configured.
- Adds `c99-complex` except under MSVC and GPU targets, and adds `int128` when the builtins environment is not MSVC.

# Research: sources/llvm-project/lldb/test/Shell/lit.cfg.py

## Purpose

`lit.cfg.py` configures the LLDB shell test suite. It selects LLDB's shell test format, establishes test roots and suffixes, installs LLDB-specific substitutions, exposes platform/build features, and normalizes runtime environment variables used by shell tests.

## Important APIs and Data Structures

- `config.name`, `config.test_format`, `config.suffixes`, `config.excludes`, `config.test_source_root`, and `config.test_exec_root` define lit suite identity and discovery.
- `toolchain.ShTestLldb`, `toolchain.use_lldb_substitutions`, and `toolchain.use_support_substitutions` are LLDB-specific test helpers.
- `llvm_config.with_system_environment`, `llvm_config.use_default_substitutions`, and `llvm_config.feature_config` connect LLVM lit behavior to LLDB tests.
- `config.available_features` receives feature names such as `remote-linux`, `armhf-linux`, `python`, `lua`, `lzma`, `lldb-server`, `system-debugserver`, `diasdk`, and CPU-extension features.

## Control Flow

The file imports lit, LLVM, and local helper modules, then chooses internal or external shell behavior from `LIT_USE_INTERNAL_SHELL`. It sets the test format and file suffixes, propagates environment variables, adds sanitizer options, and decides whether remote Linux testing is enabled. It installs default substitutions and derives features from the target triple and `llvm-config`.

After feature setup, it deletes Clang and LLDB module caches under the test build tree, sets a 600-second per-test timeout if supported, probes native CPU features through `lit-cpuid`, and adds optional feature flags from LLDB configuration variables. Platform-specific branches handle Windows pipe mode and GNUstep PATH setup, NetBSD debug-register permissions, Darwin linker bug detection, and Python runtime environment setup.

## Dependencies

This configuration depends on lit's Python APIs, `lit.llvm`, LLDB's `helper.toolchain`, `llvm-config`, optional `lit-cpuid`, platform tools such as `/sbin/sysctl` and `xcrun ld`, and many CMake-provided `config.*` values from LLDB's generated site configuration.

## Integration Points

The suite feeds all tests under `lldb/test/Shell`. It is consumed by the LLDB CMake test targets and local `lit.local.cfg` files, including the `lldb-server` local configuration. Substitutions installed here are the contract used by shell tests for invoking `lldb`, support tools, compilers, and remote test helpers.

## Risks

Feature detection is highly platform-sensitive. Incorrect target triples, missing `lit-cpuid`, stale CMake config values, or unavailable system tools can silently skip tests or expose tests on unsupported hosts. The module-cache deletion is broad but intentional; path mistakes would cause surprising cleanup. Python environment overrides can also mask host Python issues or create DLL lookup problems if `python_root_dir` is wrong.

## Test and Build Signals

Useful signals include lit suite discovery under the `lldb-shell` name, expected feature listings from `llvm-lit -a`, module-cache deletion notes, per-test timeout warnings on unsupported hosts, correct availability of `python` and `lldb-server` features, and successful shell tests that rely on `%lldb`, support substitutions, and Python DLL/library lookup.

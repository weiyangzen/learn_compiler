# Research: sources/llvm-project/libcxx/utils/libcxx/test/dsl.py

## Purpose
This module defines libc++'s Python DSL for lit configuration probes, features, parameters, and configuration actions.

## Important APIs and Data Structures
Exception types are `ConfigurationError`, `ConfigurationCompilationError`, and `ConfigurationRuntimeError`. Probe helpers include `sourceBuilds()`, `programOutput()`, `programSucceeds()`, `tryCompileFlag()`, `hasCompileFlag()`, `runScriptExitCode()`, `commandOutput()`, `hasAnyLocale()`, `compilerMacros()`, and `featureTestMacros()`.

Configuration actions derive from `ConfigAction`: `AddFeature`, `AddFlag`, `AddFlagIfSupported`, `AddCompileFlag`, `AddLinkFlag`, `PrependLinkFlag`, `AddOptionalWarningFlag`, and `AddSubstitution`. `Feature` represents auto-detected capabilities. `Parameter` represents user-configurable lit parameters with parsing, defaults, choices, and actions.

## Control Flow
Expensive probes are wrapped by `_memoizeExpensiveOperation()`, which stores persistent pickle caches under `config.test_exec_root/__config_cache__`. Probe helpers create fake lit tests via `_makeConfigTest()`, execute commands through `libcxx.test.format._executeScriptInternal()`, and interpret compile/run results. `Feature.getActions()` checks its predicate and returns an implicit `AddFeature` plus optional actions. `Parameter.getActions()` resolves a command-line or config/default value and maps it to actions.

## Dependencies
It imports `os`, `pickle`, `platform`, `shutil`, `tempfile`, `libcxx.test.format`, and several `lit` modules. It depends on libc++ test substitutions such as `%{cxx}`, `%{flags}`, `%{compile_flags}`, `%{link_flags}`, and `%{exec}`.

## Integration Points
All feature modules import this DSL to detect compilers, platforms, macros, locales, and tools. `libcxx.test.config.configure()` consumes `Feature` and `Parameter` objects and applies their actions. The test format uses the same substitution model for real test execution.

## Risks
Persistent cache updates are atomic by rename but not fully synchronized semantically across concurrent lit invocations. Probe behavior depends on substitutions and remote execution, so compile/run checks can be expensive or target-sensitive. `AddFlag` and related actions assert support before mutating substitutions, which can fail configuration early. Parameter parsing converts bool/list strings and can reject missing defaults or invalid choices.

## Test/Build Signals
Signals include lit configuration completing with cached probes, expected features appearing in `available_features`, supported flags being appended to substitutions, and failed probes raising clear configuration errors rather than later test failures.

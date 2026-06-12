# Research: sources/llvm-project/libcxx/utils/libcxx/test/config.py

## Purpose
This module applies libc++ lit parameters and auto-detected features to a `TestingConfig`.

## Important APIs and Data Structures
`configure(parameters, features, config, lit_config)` is the main API. `_getSubstitution()` retrieves a substitution by key, and `_appendToSubstitution()` appends text to an existing substitution value. Parameters and features are expected to expose `getActions()` and `pretty()` methods from `libcxx.test.dsl`.

## Control Flow
`configure()` copies the process environment into `config.environment`. It applies parameter actions first, logging debug messages, then applies feature actions in order. Finally it logs core substitutions and notes the complete sorted feature set.

## Dependencies
It imports Python `os`. It depends on lit configuration objects having `name`, `substitutions`, `available_features`, and on `lit_config` providing `params`, `note()`, and `dbg()`.

## Integration Points
This is the bridge between declarative `Parameter`/`Feature` objects and the mutable lit configuration used by libc++ tests. It is normally called by lit configuration files after substitutions and parameter lists are defined.

## Risks
Feature order matters because later feature predicates can depend on earlier `available_features`. Missing required substitutions are only surfaced when logging or by the test format. Actions mutate the shared config in place, so parameter ordering can affect compile/link flags.

## Test/Build Signals
Lit debug output showing applied parameter and feature actions is the main signal. A successful lit configuration should print core substitutions and a complete available-feature list.

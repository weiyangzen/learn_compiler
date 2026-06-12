# Research: sources/gcc/libstdc++-v3/include/bits/version.def

## Purpose
This file is the source-of-truth data table for libstdc++ feature-test macro generation. It is not C++ code; it is an AutoGen definition file consumed by `version.tpl` to emit the macro definitions that later surface through generated version headers.

## Important APIs/Data Structures
The core data structure is the repeated `ftms = { ... };` entry. The schema documented at the top of the file defines:

- `name` for the logical feature identifier,
- optional `stdname` or `no_stdname` to control the emitted public macro name,
- one or more `values` blocks containing `v`,
- and optional conditions `cxxmin`, `gnuxxmin`, `gthread`, `hosted`, `cxx11abi`, and `extra_cond`.

The top comments also define the consumer’s logical selection rule: strict-vs-gnu language mode, minimum dialect version, thread support, hosted/freestanding mode, old/new string ABI, and any free-form extra condition all participate in whether a specific `values` entry applies.

Representative visible entries include library-wide gates such as `integer_sequence`, `constant_wrapper`, `variant`, `raw_memory_algorithms`, `node_extract`, `unordered_map_try_emplace`, `memory_resource`, and many more. Some features have multiple version values keyed by language mode or implementation capabilities.

## Control Flow
The control flow is externalized into the generator, but the file’s comments describe it clearly:

1. Iterate feature entries in file order.
2. For each entry, evaluate candidate `values` blocks against standard mode and configuration conditions.
3. Emit the selected standard macro name, unless `no_stdname` suppresses it.

The topological-order note is important: later entries may refer to earlier ones, so the file order itself is part of the control logic. This is configuration data with dependency ordering, not just a flat list.

## Dependencies
The explicit dependency is `version.tpl`, referenced by `AutoGen Definitions version.tpl;`. Implicit dependencies are all configuration macros mentioned in conditions, including `_GLIBCXX_HAS_GTHREADS`, `_GLIBCXX_USE_CXX11_ABI`, `_GLIBCXX_HOSTED`, compiler feature macros such as `__cpp_concepts`, and implementation capability macros such as `_GLIBCXX_FLOAT_IS_IEEE_BINARY32`.

The generated output integrates with `bits/version.h` and any public headers that expose feature-test macros.

## Integration Points
This file is the policy layer that connects implemented library features to standardized macro reporting. It must stay synchronized with:

- actual library implementation availability,
- language-version gates in headers,
- hosted/freestanding configuration,
- thread support,
- ABI-sensitive features,
- and compiler capability checks used elsewhere in the library.

It also interacts indirectly with standards conformance tests, because those tests often validate the exact macro values emitted for a given build mode.

## Risks
The primary risk is drift between the data file and the real implementation. If a feature macro is enabled too early, too late, or under the wrong condition, users can observe conformance mismatches even when the underlying implementation is otherwise correct.

Because some entries have multiple `values` blocks, the ordering and condition logic matter. A mistaken condition or a misplaced entry can change the chosen macro value only for specific combinations of standard mode, ABI, hosted/freestanding, or thread support, which makes regressions configuration-sensitive.

## Test/Build Signals
Signals here are generated-header and conformance signals rather than direct compilation of this file:

- AutoGen/template generation must succeed.
- Generated version headers should expose the expected macro names and values in each language mode.
- Tests should cover strict and GNU dialects, hosted and freestanding builds, thread/no-thread configurations, and old/new C++11 ABI modes where relevant.
- Feature-specific conformance tests are valuable because they catch mismatches between macro advertisement and real implementation availability.

Any change to this file should be treated as externally visible standards-surface work, even though the file itself is only generator input.

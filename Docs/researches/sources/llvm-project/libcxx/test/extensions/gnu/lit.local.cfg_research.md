# Research: sources/llvm-project/libcxx/test/extensions/gnu/lit.local.cfg

## Purpose
`sources/llvm-project/libcxx/test/extensions/gnu/lit.local.cfg` is a lit local configuration file for a libc++ extension test subtree.

## Important APIs/Data Structures
Important data is the small Python configuration body: `# Only libc++ and libstdc++ have any gnu extensions
if ("stdlib=libc++" not in config.available_features and
    "stdlib=libstdc++" not in config.available_features):
    config.unsupported = True`.

## Control Flow
Lit reads this file while discovering tests in the directory and applies the local configuration before executing child tests.

## Dependencies
Its dependencies are lit's `config` object and the feature names used by the assignment.

## Integration Points
It integrates the directory with libc++'s test feature system, usually by adding or requiring an extension-specific feature.

## Risks
Risks are minimal but feature-name drift can silently skip or misclassify all tests below this directory.

## Test/Build Signals
Signals are lit discovery showing the expected local feature behavior and child tests being selected or skipped consistently.

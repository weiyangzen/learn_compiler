# Research: sources/llvm-project/clang/include/clang/DependencyScanning/DependencyConsumer.h

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/DependencyScanning/DependencyConsumer.h`
Purpose: sink interface for receiving dependency scanning results. Important symbols: virtual handlers for std module info, build commands, dependency output options, file deps, prebuilt/module deps, direct module deps, visible modules, and context hash. Dependencies: `DependencyGraph.h` data types. Integration role: decouples scanner execution from output format/storage. Risks/study notes: only `handleDependencyOutputOpts`, `handleFileDependency`, `handlePrebuiltModuleDependency`, `handleModuleDependency`, `handleDirectModuleDependency`, `handleVisibleModule`, and `handleContextHash` are pure virtual; command and std-module callbacks are optional.

# Research: sources/llvm-project/flang/examples/FeatureList/FeatureList.cpp

## Purpose
This file implements a parse-tree plugin that records frequencies of many Flang parser node types and prints a sorted feature list.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type NodeVisitor`
- `type FeatureListAction`
- `function Pre`
- `function record`
- `function Post`
- `function READ_FEATURE_CUST`
- `function sortNodes`
- `function Walk`
- `function frequencies`
- `function sort`
- `macro READ_FEATURE_CUST`
- `macro READ_FEATURE`

## Control Flow
At runtime Flang loads the plugin, constructs the registered `PluginParseTreeAction`, calls `executeAction()`, and the action walks the parser tree with a local visitor before printing or writing results.

## Dependencies
Direct source dependencies include:
- `"flang/Frontend/FrontendActions.h"`
- `"flang/Frontend/FrontendPluginRegistry.h"`
- `"flang/Parser/parse-tree-visitor.h"`
- `"flang/Parser/parse-tree.h"`
- `"flang/Parser/parsing.h"`
- `<algorithm>`
- `<cstring>`
- `<unordered_map>`
- `<utility>`
- `<vector>`

## Integration Points
This file integrates with the example plugin CMake target and Flang frontend plugin registry.

## Risks
The visitor list must track parse-tree type churn; missing a new node type makes feature counts incomplete without producing a build error.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.

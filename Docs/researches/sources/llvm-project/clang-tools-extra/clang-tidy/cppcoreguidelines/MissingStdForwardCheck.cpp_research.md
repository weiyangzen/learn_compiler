# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/MissingStdForwardCheck.cpp

## Purpose
Implements C++ Core Guidelines F.19 diagnostics for forwarding reference parameters that are never forwarded inside the function body.

## Important APIs/data structures
Defines matchers for forwarding-reference template parameters, pack expansion handling, same-name bound nodes, lambda capture forms, and option `ForwardFunction`.

## Control flow
`registerMatchers()` binds template rvalue-reference parameters, excludes unused parameters and deleted functions, then searches the function body or captured lambdas for a configured forward call using the parameter. If no such call exists, `check()` reports the parameter.

## Dependencies
Uses AST matchers, template parameter/type APIs, lambda capture APIs, unevaluated-context utilities, and source traversal policy from the header.

## Integration points
Registered as `cppcoreguidelines-missing-std-forward` in the listed module.

## Risks
The matcher is conservative around explicit object parameters with constraints and may suppress some warnings; forwarding through wrappers or aliases may be missed unless `ForwardFunction` is configured.

## Test/build signals
Tests should cover function templates, parameter packs, const rvalue refs, unused attrs, lambda captures by ref/default/init-capture, custom forward function option, deleted functions, and unevaluated contexts.

# Research: sources/llvm-project/libcxxabi/src/demangle/ItaniumNodes.def

## Purpose
`ItaniumNodes.def` is the central node-kind list for the Itanium demangler AST. It is included by `ItaniumDemangle.h` with different definitions of the `NODE` macro to generate the `Node::Kind` enum and the `Node::visit` dispatch switch.

## Important APIs/Data Structures
The only interface is the required macro contract:

```c
#define NODE(NodeKind) ...
#include "ItaniumNodes.def"
```

The file intentionally emits a preprocessor error if `NODE` is not defined. Entries name all concrete node classes used by the demangler, including types, names, template constructs, substitutions, expressions, literals, requirements, explicit object parameters, and pack indexing.

## Control Flow
There is no runtime control flow in this file. Its compile-time flow is macro expansion: every `NODE(X)` line becomes whatever the includer needs, such as `KX,` in an enum or a `case KX:` branch in a visitor.

The file undefines `NODE` at the end, limiting macro leakage after inclusion.

## Dependencies
The file has no includes of its own. Its correctness depends on each listed token matching a concrete node type in `ItaniumDemangle.h`, because the visitor casts to those class names and the enum refers to the generated `K*` identifiers.

## Integration Points
`ItaniumDemangle.h` includes this file in `Node::Kind` and `Node::visit`. Any code that adds, removes, or renames a demangler AST node must update this list in sync with the class definition and parsing/printing code.

It is also copied to LLVM's demangle include tree by `cp-to-llvm.sh`, so it participates in the shared libc++abi/LLVM demangler contract.

## Risks
If a node class exists but is missing from this list, `Node::Kind` cannot represent it consistently and `visit` cannot dispatch it. If a listed name lacks a corresponding class definition, compilation fails when `Node::visit` tries to cast.

The ordering is part of generated enum values. Code should not rely on stable numeric values, but reordering can still affect debugging, dumps, or downstream assumptions if any exist outside this subset.

## Test/Build Signals
The primary signal is compile-time: `ItaniumDemangle.h` must build after any node-list change. Runtime demangle tests exercise whether new kinds are parsed and printed correctly, but node-list drift is usually caught immediately by compiler errors in enum generation or `Node::visit`.

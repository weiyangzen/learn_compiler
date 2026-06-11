# Research: sources/llvm-project/llvm/lib/Demangle/RustDemangle.cpp

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/Demangle/RustDemangle.cpp`
- Purpose: parser/printer for Rust v0 mangled symbols beginning with `_R`.
- Important symbols: `rustDemangle`, `Demangler::demangle`, `demanglePath`, `demangleType`, `demangleFnSig`, `demangleConst`, `decodePunycode`, `parseBase62Number`, `parseIdentifier`.
- Dependencies/configuration: uses shared demangle utilities (`OutputBuffer`, `ScopedOverride`, `starts_with`) but otherwise is self-contained. Internal state tracks recursion depth, current input position, lifetime binders, and whether output should be suppressed.
- Integration role: provides LLVM’s Rust symbol demangling path parallel to Itanium/MSVC demanglers, including types, traits, impl paths, lifetimes, const generics, and punycode identifiers.
- Risks: backreferences can jump earlier in the same symbol, so the parser carefully suppresses printing during speculative reparsing and bounds recursion with `MaxRecursionLevel`. Invalid binder/lifetime counts are explicitly rejected to avoid excessive output. `parseHexNumber` and base62 parsing are overflow-checked.
- Study notes: the implementation is close to the RFC grammar embedded in comments. The main idea is one-pass parse-and-print rather than AST construction. `LeaveGenericsOpen` exists specifically for dyn-trait associated type bindings.

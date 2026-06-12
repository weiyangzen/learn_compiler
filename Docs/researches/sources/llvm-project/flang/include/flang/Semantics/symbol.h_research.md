# Research: sources/llvm-project/flang/include/flang/Semantics/symbol.h

## Purpose
Defines `Symbol`, the central semantic representation of named Fortran entities, and the detail variants that describe modules, subprograms, objects, procedures, derived types, generics, associations, common blocks, OpenMP/OpenACC metadata, reductions, and mappers.

## Important APIs/Data Structures
`Details` is a `std::variant` over detail classes including `ModuleDetails`, `SubprogramDetails`, `ObjectEntityDetails`, `ProcEntityDetails`, `AssocEntityDetails`, `DerivedTypeDetails`, `UseDetails`, `HostAssocDetails`, `GenericDetails`, `ProcBindingDetails`, `NamelistDetails`, `CommonBlockDetails`, `TypeParamDetails`, `UserReductionDetails`, and `MapperDetails`. `Symbol::Flag` carries semantic, OpenACC, and OpenMP flags. `Symbol` exposes attrs, flags, scope, size/offset, detail accessors, `GetUltimate`, type/rank/corank queries, bind names, explicit-interface checks, parent-component queries, and dumping.

## Control Flow
Symbols are created only through the `Symbols<BLOCK_SIZE>` allocator used by scopes. Detail access uses variant visitation. `GetUltimate` recursively follows use/host associations. Rank, corank, and type resolution recurse through functions, procedure bindings, associations, generics, and interfaces with a depth guard.

## Dependencies
Depends on semantic types, enum sets, references, module-dependences, Fortran support enums, LLVM OpenMP clauses, and LLVM dense map support.

## Integration Points
Every semantic pass consumes or mutates symbols. Scopes own symbols; program trees reference subprogram name details; OpenMP/OpenACC directives set flags/details; module serialization and lowering depend on detail payloads.

## Risks
The variant is broad and replacement rules are delicate. Recursive association/interface chains can be cyclic, hence depth guards. Many flags encode clause state, so adding directives or attributes requires synchronized updates across semantic checks and printing.

## Test/Build Signals
Signals include semantic tests for use/host association, generic resolution, type-bound procedures, PDTs, common blocks, OpenMP/OpenACC clauses, CUDA/OpenACC routine metadata, rank/corank queries, and module-file round trips.

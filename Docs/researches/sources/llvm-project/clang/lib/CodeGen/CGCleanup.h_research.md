# Research: sources/llvm-project/clang/lib/CodeGen/CGCleanup.h

Source group: `group-004874-a7fe8bc9e513`
Grouped report: `Docs/researches/groups/group-004874-a7fe8bc9e513_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGCleanup.h`
- Purpose: declares the exception/cleanup scope model used by Clang CodeGen to build zero-cost EH and structured cleanup IR.
- `CatchTypeInfo` wraps catch-handler RTTI plus flags, reflecting MS C++ ABI needs where catch typing is not just a single RTTI pointer.
- `EHScope` is the common base for all scope types. It tracks scope kind, cached landing pad / EH dispatch blocks, and enclosing EH scope, providing the shared metadata needed by stack iteration and lazy block creation.
- `EHCatchScope` models typed catch handlers with an inline variable-sized `Handler[]` tail allocation. Each handler stores `CatchTypeInfo` and a target `BasicBlock`. `clearHandlerBlocks` makes ownership explicit.
- `EHCleanupScope` is the key type for deferred cleanup emission. It records whether the cleanup applies on normal and/or EH edges, whether it is active, lifetime-marker/fake-use/SEH-finally flags, optional active-flag storage, lazily created normal entry block, enclosing normal/EH scopes, fixup depth, and branch-threading metadata.
- `EHCleanupScope::ExtInfo` holds the branch-threading side tables: a set of all threaded branch destinations plus distinct branch-afters and their discriminator indices.
- `EHCleanupScope::AuxillaryAllocas` is a noteworthy optimization/safety mechanism: it tracks allocas created only for a cleanup and deletes them with dependent instructions if the cleanup is never emitted. `MarkEmitted` flips that ownership.
- `EHFilterScope` models exception specifications / filter scopes using another variable-sized tail allocation of filter values.
- `EHTerminateScope` is the minimal scope type representing “any exception here terminates”.
- `EHScopeStack::iterator` is a non-stable pointer iterator over the manually packed arena, with kind-sensitive increment logic. The paired stable-iterator APIs let callers survive reallocations/growth.
- `EHPersonality` centralizes personality-function selection and traits such as funclet-pad usage, MSVC-vs-Wasm-vs-Itanium-like behavior, and optional catchall rethrow helpers.
- Dependencies visible here: `EHScopeStack.h`, `Address.h`, LLVM ADT containers, LLVM IR instruction/block/value types. `CGCleanup.cpp` is the concrete implementation; `CGClass.cpp` consumes the cleanup abstraction through pushed cleanup structs.
- Integration role: this header defines the data model that all lifetime-sensitive codegen uses, from temporary destruction to constructor partial-cleanup stacks to exception filters and MSVC funclets.
- Risks: variable-sized tail objects plus manual alignment assumptions are fragile; the bitfield-packed state machine in `EHCleanupScope` has many orthogonal flags; iterator correctness depends on size computations matching construction exactly.
- Study notes: start with `EHScope` kinds, then `EHCleanupScope` fields, then `iterator`/stable-iterator mechanics, and finally `EHPersonality`. Most behavior questions are answered by mapping these declarations to `CGCleanup.cpp` implementations.

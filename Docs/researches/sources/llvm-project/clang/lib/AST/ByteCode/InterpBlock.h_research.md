# Research: sources/llvm-project/clang/lib/AST/ByteCode/InterpBlock.h

Source group: `group-004823-4737522b5237`
Grouped report: `Docs/researches/groups/group-004823-4737522b5237_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/InterpBlock.h`
Purpose: defines the interpreter’s storage object model: `Block` for live storage plus metadata/data payload, and `DeadBlock` for deferred reclamation after lifetime end.

Important symbols/configuration:
- Memory-layout contract in the header comment:
  - `Block` header
  - optional metadata (`Desc->getMetadataSize()`)
  - actual data (`Desc->getSize()`)
- Access flags: `ExternFlag`, `DeadFlag`, `WeakFlag`, `DummyFlag`.
- Core state:
  - `Desc`, `Pointers`, `DeclID`, `EvalID`
  - `IsStatic`, `IsInitialized`, `DynAllocId`, `AccessFlags`
- Accessors and lifecycle:
  - `data()`, `rawData()`, `deref<T>()`, `getBlockDesc<T>()`
  - `invokeCtor()`, `invokeDtor()`
  - `isAccessible()` defined as `AccessFlags == 0`
- Friend surface includes `Pointer`, `InterpState`, `DynamicAllocator`, `Program`.
- `DeadBlock` wraps a `Block` and links into a doubly-linked dead-block list.

Dependencies:
- `Descriptor` defines storage layout, constructors/destructors, qualifiers, and metadata size.
- Forward declarations for `Pointer`, `InterpState`, `DeadBlock`; LLVM raw stream for dumping.

Integration role:
- `Block` is the concrete memory cell used by locals, globals, temporaries, and dynamic allocations in the VM. It bridges descriptor-driven type layout with runtime pointer tracking and initialization state.

Risks:
- Extensive `reinterpret_cast` use makes layout assumptions non-negotiable.
- `isAccessible()` collapsing all flag checks into `AccessFlags == 0` means flag composition semantics are central to higher-level legality checks.
- `invokeCtor()` zeroes raw storage then calls descriptor-supplied ctor hooks; descriptor correctness is mandatory.
- `DynAllocId` and `EvalID` are small but important identity hooks for allocation/lifetime diagnostics.

Study notes:
- Start with the layout comment; most pointer math elsewhere depends on it.
- `Block` is not just bytes; it also owns pointer-backlink state and access/lifetime classification.
- `DeadBlock` explains how the interpreter delays actual frees until all abstract pointers are gone.

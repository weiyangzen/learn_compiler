# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryData.h

## Purpose
`BinaryData` represents an allocatable entity in a binary file, such as a data object, jump table, or function-like symbol. It captures symbols, section membership, address/size/alignment, movability, output placement, and parent-child nesting.

## Important APIs/Data Structures
The class stores a vector of `MCSymbol *`, a `BinarySection *`, original address/size/alignment, symbol flags, optional output section/offset, and a `Parent` pointer for contained objects. It provides symbol/name queries, section/output-section access, address/range tests, root/atomic-root traversal, `merge`, movability setters, output-location setters, and printing.

The file also defines `AddressAccess` and `MemoryAccessProfile`, which aggregate memory profiling information per instruction and provide equality/printing helpers.

## Control Flow
`BinaryContext` constructs and manages `BinaryData`. Objects may be nested, merged, marked immovable, assigned output locations, and later queried by relocations, memory profiles, or section reordering. `getRootData` and `getAtomicRoot` walk upward through parents to find the top-level or relocation-relevant object.

## Dependencies
The header depends on LLVM `Twine`, `MCSymbol`, raw streams, and standard strings/vectors. It forward declares `BinarySection` and relies on BOLT subclasses such as jump tables overriding `isJumpTable`.

## Integration Points
`BinaryContext` owns the symbol maps and object nesting updates that create and organize `BinaryData`. `BinarySection` hashes and reorders `BinaryData` contents. Memory profiling records use `BinaryData *` to tie observed memory accesses to registered binary objects.

## Risks
The class is non-copyable and raw-pointer based; callers must respect ownership by `BinaryContext`. `getSymbol()` assumes at least one symbol exists. Parent nesting affects atomicity and movability, so incorrect nesting can break relocations or data reordering. Output section access assumes an output section has been assigned.

## Test/Build Signals
Validation should cover symbol lookup, object containment, parent/root behavior, data movement/output offsets, section name reporting, jump-table subclass behavior, and memory profile formatting. Build coverage comes from users constructing `BinaryData` through `BinaryContext`.

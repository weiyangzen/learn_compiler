# Research: sources/llvm-project/clang/lib/AST/ByteCode/Floating.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Floating.h`
Purpose: Defines the VM floating-point wrapper with compact in-place or external-memory storage.

Important symbols/configuration: `ALLOCATE_ALL` debug macro can force heap-backed storage for all floats; `Floating` stores either a single-word `Val` or `uint64_t *Memory` plus APFloat semantics enum. Provides conversions, comparison, classification, printing, serialization/deserialization, memory bitcasting, and arithmetic (`add`, `sub`, `mul`, `div`, `increment`, `decrement`, `neg`). `singleWord()` optimizes small formats into inline storage.

Dependencies: Uses `Primitives.h`, Clang `APValue`, LLVM `APFloat`/`APInt`, and floating semantics helpers.

Integration role: This is the runtime representation for `PT_Float`, used by descriptors, opcode streams, and evaluators.

Risks: Ownership is external when constructed from a memory buffer; misuse can alias or outlive storage. Serialization layout depends on storing raw `Semantics` enum bytes, so compatibility is tightly coupled to LLVM internals.

Study notes: The split between inline and external storage is a recurring pattern across variable-width numeric wrappers in this subsystem.

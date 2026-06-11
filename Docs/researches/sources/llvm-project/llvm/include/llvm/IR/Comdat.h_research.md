# Research: sources/llvm-project/llvm/include/llvm/IR/Comdat.h

Source group: `group-006198-c29000c69479`
Grouped report: `Docs/researches/groups/group-006198-c29000c69479_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/Comdat.h`
- Declares `llvm::Comdat`, LLVM’s representation of a COMDAT group descriptor.
- Core model is a unique `(name, SelectionKind)` pair, with `SelectionKind` values `Any`, `ExactMatch`, `Largest`, `NoDeduplicate`, and `SameSize`.
- Internal state includes a backpointer to the owning `Module`’s `StringMapEntry<Comdat>`, the current selection kind, and a `SmallPtrSet` of `GlobalObject*` users.
- APIs expose `getSelectionKind`, `setSelectionKind`, `getName`, `print`, `dump`, and `getUsers`; mutation of users is private to `Module`/`GlobalObject`.
- Integration role: represents linker-visible COMDAT policy in IR while ensuring “same name, conflicting selection kind” is structurally unrepresentable.
- Risks/study notes: move construction is exposed, copy is deleted, and correctness depends on private ownership/update paths in `Module`; user tracking suggests lifetime and uniqueness are centrally managed rather than standalone.

# Research: sources/llvm-project/llvm/lib/CodeGen/AllocationOrder.h

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AllocationOrder.h`
Defines the `AllocationOrder` abstraction and iterator over preferred physical registers for a virtual register, with negative iterator positions indexing the hint list first and `IterationLimit` suppressing the fallback order when `HardHints` is true. Dependencies are light (`ArrayRef`, `SmallVector`, `Register`), and integration is any allocator logic that wants “hints then remaining allocatable order”. Risks/study notes: the iterator arithmetic is intentionally signed and slightly tricky, and correctness depends on callers respecting that hints are filtered out from the later full-order walk.

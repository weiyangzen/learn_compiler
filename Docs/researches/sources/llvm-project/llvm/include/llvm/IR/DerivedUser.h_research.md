# Research: sources/llvm-project/llvm/include/llvm/IR/DerivedUser.h

Source group: `group-006201-4a97a4694ce2`
Grouped report: `Docs/researches/groups/group-006201-4a97a4694ce2_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/DerivedUser.h`
Purpose: provides a sanctioned but discouraged escape hatch for code outside `lib/IR` to subclass `User` and reuse LLVM use-def machinery.

Important symbols/configuration: `DerivedUser` only adds a stored `DeleteValueTy` callback and forwards `Type`, value kind (`VK`), and allocation info into `User`.

Dependencies/integration: depends on `llvm/IR/User.h`; `Value` is a friend, so destruction/lifetime is coordinated with core IR internals rather than normal public inheritance patterns.

Risks: the file explicitly calls this a loophole. Extending `User` outside `lib/IR` means external code depends on internal object layout/lifetime conventions, which is fragile across API evolution.

Study notes: this header is intentionally minimal; the important takeaway is policy, not mechanics. If a class can avoid inheriting `User`, LLVM wants that.

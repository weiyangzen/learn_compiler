# Research: sources/llvm-project/clang/test/Sema/attr-unavailable-message.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-unavailable-message.c`
Purpose: verifies `unavailable`/`deprecated` diagnostics and custom messages. Symbols `foo`, `dfoo`, `bar`, `quux*`, `unavail`, and enums `foo`/`fee` cover message arity, string literal requirements, use-site diagnostics, suppression inside unavailable functions, and enum constant/type propagation. Integration role: locks note/error wording and propagation from declarations to references; risk: enum-level unavailability causes both type and enumerator diagnostics.

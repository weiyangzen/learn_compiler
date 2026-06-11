# Research: sources/llvm-project/llvm/include/llvm/Target/GlobalISel/RegisterBank.td

Source group: `group-006240-c93aa2299af8`
Grouped report: `Docs/researches/groups/group-006240-c93aa2299af8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/GlobalISel/RegisterBank.td`
- Purpose: minimal TableGen schema for GlobalISel register-bank descriptions.
- Important symbols/configuration: `class RegisterBank<string name, list<RegisterClass> classes>` with fields `Name` and `RegisterClasses`.
- Dependencies: depends only on `RegisterClass` definitions from target register descriptions.
- Integration role: targets instantiate this to describe logical register banks and which register classes belong to each bank; later TableGen/codegen stages consume these records for register-bank selection support.
- Risks: the schema is intentionally tiny, so semantic validation must happen elsewhere; incorrect class membership would affect bank selection behavior downstream.
- Study notes: this file is only a data model, not behavior. The useful context lives in target `.td` files that instantiate `RegisterBank`.

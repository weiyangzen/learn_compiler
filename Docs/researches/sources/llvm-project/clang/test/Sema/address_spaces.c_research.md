# Research: sources/llvm-project/clang/test/Sema/address_spaces.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/address_spaces.c`
Broad semantic test for address-space attributes in C. It checks illegal parameter qualification, missing type specifiers, multiple/duplicate address spaces, automatic variables and compound literals with address spaces, bounds/overflow of attribute arguments, invalid qualification of function types and fields, pointer conversions between spaces, and expression diagnostics for mixed-space pointers. This is a core frontend semantics file; risk is broad because it covers parsing, type building, and expression checking together.

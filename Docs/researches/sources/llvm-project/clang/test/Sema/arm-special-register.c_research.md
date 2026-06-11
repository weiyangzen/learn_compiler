# Research: sources/llvm-project/clang/test/Sema/arm-special-register.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-special-register.c`
Builtin string-literal/register-name validator for `__builtin_arm_{w,r}sr*`. It checks literal-only requirements, accepted generic and coprocessor-form register strings, and rejection of malformed or width-incompatible register names for 32-bit, pointer, and 64-bit accesses. Integration is with Arm special-register parser logic in builtins.

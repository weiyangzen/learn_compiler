# Research: sources/llvm-project/clang/test/Sema/aarch64-special-register.c

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-special-register.c`
- Purpose: semantic validation for AArch64 special-register builtins `__builtin_arm_{w,r}sr*`.
- Key symbols/config: no headers; tests string-literal requirement, named-register aliases, numeric encodings like `"0:1:2:3:4"`, invalid encodings, and constant/range requirements for specific PSTATE-like writes (`spsel`, `daifclr`, `allint`, `pm`).
- Coverage: write/read, pointer, 64-bit, and 128-bit forms; includes normalization equivalence comments for `"ICC_CTLR_EL3"`, `"s3_6_c12_c12_4"`, and `"3:6:12:12:4"`.
- Integration role: checks frontend parsing/validation of sysreg operands before codegen, including builtin-specific immediate constraints.
- Risks/study notes: this is a frontend contract file, so diagnostics are tightly coupled to register parser rules; the `wsr64_4` body oddly calls `__builtin_arm_wsr` rather than `wsr64`, which is intentional only if testing shared diagnostics rather than width-specific behavior.

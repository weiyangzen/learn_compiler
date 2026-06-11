# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiCallingConv.td

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiCallingConv.td`
- Purpose: TableGen calling-convention definitions for Lanai.
- Important config: `CC_Lanai32`, `CC_Lanai32_Fast`, `RetCC_Lanai32`, and empty callee-saved set `CSR`.
- Dependencies/integration: feeds generated calling-convention lowering and register assignment logic.
- Risks/study notes: only `i32` register passing/returning is explicit here; promotion and stack assignment rules are simple but any ABI changes belong here first.

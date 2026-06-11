# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelLowering.cpp

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYISelLowering.cpp`
- Purpose: main target-lowering implementation from LLVM IR DAG nodes to CSKY-specific DAG/machine patterns, including legality setup, calling convention handling, address materialization, TLS, varargs, returns, and custom pseudo expansion.
- Important symbols/configuration: constructor configures operation actions by subtarget (`hasE2`, `has2E3`, hard-float variants); call/return lowering uses `CCAssignFnForCall` / `CCAssignFnForReturn`, `unpack64`, `LowerFormalArguments`, `LowerCall`, and `LowerReturn`; address lowering funnels through `getAddr`, target constant-pool wrappers, `LowerGlobalAddress`, `LowerConstantPool`, and TLS helpers `getStaticTLSAddr` / `getDynamicTLSAddr`.
- Integration, risks, study notes: tightly coupled to `CSKYConstantPoolValue`, `CSKYMachineFunctionInfo` PIC label allocation, calling-convention TableGen output, and later constant-island handling; key study areas are f64-on-i32-pair ABI paths, `emitSelectPseudo` CFG expansion for select pseudos, PIC/GOT/TLS relocation construction, and the fact that tail-call optimization is currently disabled.

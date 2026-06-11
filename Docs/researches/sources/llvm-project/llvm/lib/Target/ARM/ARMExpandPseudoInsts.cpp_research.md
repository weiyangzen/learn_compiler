# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMExpandPseudoInsts.cpp

Source group: `group-006474-07abb9bd7deb`
Grouped report: `Docs/researches/groups/group-006474-07abb9bd7deb_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMExpandPseudoInsts.cpp`
Purpose: post-RA `MachineFunctionPass` that expands ARM/Thumb pseudo-instructions into concrete machine instructions so later scheduling, layout, and emission operate on real encodings.

Important symbols/configuration:
- `ARMExpandPseudo` owns target context (`TII`, `TRI`, `STI`, `AFI`) and expands one instruction at a time via `ExpandMI`.
- `VerifyARMPseudo` optionally runs `MF.verify()` after expansion.
- `NEONLdStTableEntry` plus the giant sorted `NEONLdStTable` drive table-based lowering of many NEON load/store pseudos; fields capture real opcode, load/store, writeback form, register spacing, element count, and operand-copy quirks.
- Helper routines cover major pseudo families:
  - `ExpandVLD`, `ExpandVST`, `ExpandLaneOp`, `ExpandVTBL`, `ExpandMQQPRLoadStore`
  - 32-bit immediate materialization: `ExpandTMOV32BitImm`, `ExpandMOV32BitImm`
  - CMSE hardening/save-restore sequences: `CMSEClear*`, `CMSESaveClearFPRegs*`, `CMSERestoreFPRegs*`
  - atomic compare-swap loop lowering: `ExpandCMP_SWAP`, `ExpandCMP_SWAP_64`

Dependencies:
- Pulls in ARM subtarget/instr/register info, ARM constant-pool value creation, machine frame/jump-table/live-reg helpers, and MC asm info.
- Several transformations are subtarget- and ABI-sensitive: Thumb1 vs Thumb2, ARMv6T2+, Windows relocation rules, V8-M/V8.1-M security features, hard-float availability, endianness.

Integration role:
- This pass is late codegen glue: it turns MIR pseudos from earlier lowering/isel phases into actual instruction sequences while preserving memrefs, implicit operands, call info, bundle requirements, and live-ins.
- It interfaces directly with constant-pool machinery when expanding thread-pointer and global-address pseudos using `ARMConstantPoolConstant`/`ARMConstantPoolSymbol`.
- Some expansions deliberately create CFG structure, not just instruction substitution, notably compare-swap loops and CMSE secure-call/return sequences.

Risks:
- Table-driven NEON lowering is brittle: pseudo opcode ordering must stay sorted and operand conventions must match the table metadata exactly.
- Many expansions preserve subtle metadata: kill/dead/undef flags, implicit operands, memoperands, additional call info, Windows bundling constraints. Missing any of these can create backend miscompiles.
- Security-related CMSE code contains mitigation logic for specific CVEs; reordering or “simplifying” these sequences is risky.
- Immediate materialization paths differ sharply by ISA level and symbol-vs-immediate operand kind; Windows address operands cannot be split freely.

Study notes:
- The visible file is best studied in slices: NEON table-driven expansion, immediate/global materialization, CMSE security pseudos, and atomic cmp-swap lowering are largely separate subsystems.
- `ExpandMI` is the dispatch hub; when tracing a pseudo, find its case there, then follow the helper.
- The constant-pool interaction here is a useful bridge to `ARMConstantPoolValue.*`: pseudos like `TPsoft`, `LDRLIT_*`, and `MOV_ga_pcrel*` create ARM-specific constant-pool entries that the constant-island pass later relocates.

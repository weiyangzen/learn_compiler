# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPatterns.td

Source group: `group-006514-b3246b3f08e9`
Grouped report: `Docs/researches/groups/group-006514-b3246b3f08e9_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonPatterns.td`

- Purpose: main SelectionDAG-to-instruction pattern table for core Hexagon. It defines reusable `PatFrag`/`ComplexPattern` helpers, custom `HexagonISD::*` nodes, and the bulk of scalar/vector/non-HVX instruction selection for immediates, casts, compares, selects, shifts, arithmetic, bit ops, PIC, loads/stores, memops, calls, branches, and misc intrinsics.
- Important symbols/config: core helpers such as `AddrFI/AddrGA/AddrGP`, `AnyImm*`, `Combinew`, `LoReg/HiReg`, `Aext64/Zext64/Sext64`, `pf1/pf2`, `Su/Su_ni1`, and many `SDNodeXForm`s (`Log2_*`, `NegImm*`, `Splat*`, `Imm64Hi/Lo`). Selection is heavily steered by `AddedComplexity` and subtarget predicates like `HasV60/62/66/67`, `UseCompound`, `UseMEMOPS`, `UseSmallData`, `HasV67`.
- Dependencies: relies on register classes and instruction defs declared elsewhere (`IntRegs`, `DoubleRegs`, `PredRegs`, `InstHexagon` opcodes), on custom `HexagonISD` nodes lowered in C++, and on LLVM generic DAG nodes (`add`, `sext`, `fshl`, `ctlz`, etc.). Many patterns assume helper predicates/functions such as `isPowerOf2_32`, `hasOneUse`, `DetectUseSxtw`, and address selectors implemented outside this file.
- Integration role: this is the central legality/profitability encoding for Hexagon ISel. It decides when IR/DAG constructs become single instructions, compounds, split 64-bit sequences, GP/PIC forms, memops, or pseudos such as `PS_fi`, `PS_call_*`, and `PS_crash`.
- Risks: correctness depends on subtle immediate predicates, subregister assembly/disassembly, and `AddedComplexity` tuning rather than file order. Many patterns intentionally exploit one-use constraints, sign/zero-extension identities, or split 64-bit values into `HiReg/LoReg`; changes can easily regress profitability or select the wrong compound form. Comments explicitly warn against relying on ordering and against directly using `A2_combinew`.
- Study notes: the highest-signal regions are the definition block at the top, the load/store/memop sections, and the compare/select/shift sections where profitability policy is encoded. Cross-check custom nodes like `HexagonVALIGN`, `HexagonINSERT`, `HexagonDCFETCH`, and `HexagonTHREADPOINTER` with their lowering/expansion code to understand when these patterns are reachable.

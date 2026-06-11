# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.td

Source group: `group-006515-fb5bf98003ef`
Grouped report: `Docs/researches/groups/group-006515-fb5bf98003ef_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonRegisterInfo.td`
Purpose: TableGen source of the Hexagon register file, subregister indices, DWARF mappings, fake HVX pair-order registers, and all register classes used by instruction selection, allocation, and ABI logic. Important definitions include scalar `R*`/`D*`/`P*`, control/system/guest registers, HVX vectors `V*`, vector pairs `W*` and reversed pairs `WR*`, quads `VQ*`, and register classes like `IntRegs`, `DoubleRegs`, `HvxVR`, `HvxWR`, `HvxQR`, `HvxVQR`, `CtrRegs`, `SysRegs`, and `HexagonCSR`.

Dependencies/integration: feeds generated register info consumed by `HexagonRegisterInfo`, scheduling, MIR parsing/YAML, and ABI preservation masks. Risks/study notes: comments call out aliasing hazards around `USR`/`C8` and reversed vector-pair registers; reserved-control-register handling must stay in sync with `HexagonRegisterInfo.cpp`, and register-class ordering is intentionally tuned for allocation preference.

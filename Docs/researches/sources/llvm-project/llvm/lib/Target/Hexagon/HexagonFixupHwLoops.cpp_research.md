# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFixupHwLoops.cpp

Source group: `group-006506-b1ce72f26b6f`
Grouped report: `Docs/researches/groups/group-006506-b1ce72f26b6f_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonFixupHwLoops.cpp`

- Purpose: fixes hardware loop instructions whose encoded loop-start distance is too large by replacing them with constant-extended loop opcodes.
- Important configuration: `hexagon-loop-range` (`MaxLoopRange`) defaults to `200` and is marked testing-only.
- Core symbols:
  - `isHardwareLoop` matches `J2_loop0r`, `J2_loop0i`, `J2_loop1r`, `J2_loop1i`.
  - `fixupLoopInstrs` performs a two-pass scan: compute basic-block instruction offsets, then validate loop-target distance.
  - `useExtLoopInstr` replaces the opcode with `...ext` form while copying operands.
- Dependencies: `HexagonTargetMachine`, `TargetInstrInfo`, `MachineFunction`; requires `NoVRegs`, so it expects post-register-allocation style input.
- Integration role: late machine pass that corrects codegen for hardware loop range limits without changing CFG shape.
- Risks:
  - Offset computation is heuristic because final layout is unknown; alignment is approximated with `alignTo` on basic-block alignment.
  - Range check uses absolute difference between instruction offset and target block offset, so correctness depends on instruction size accounting from `HexagonInstrInfo::getSize`.
  - Only the four listed hardware loop opcodes are handled.
- Study notes: simple pass mechanically, but ABI/binary relevant because it directly protects instruction encoding validity for loop-start immediates.

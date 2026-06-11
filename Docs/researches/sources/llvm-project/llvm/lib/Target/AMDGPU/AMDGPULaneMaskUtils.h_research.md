# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULaneMaskUtils.h

Source group: `group-006436-f0b8475d3eb5`
Grouped report: `Docs/researches/groups/group-006436-f0b8475d3eb5_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPULaneMaskUtils.h`
- Purpose: header-only utility for selecting the correct EXEC/VCC registers and scalar lane-mask opcodes for wave32 versus wave64 AMDGPU subtargets.
- Important symbols: `AMDGPU::LaneMaskConstants` stores `ExecReg`, `VccReg`, and a fixed set of scalar opcode IDs such as `AndOpc`, `AndSaveExecOpc`, `BfmOpc`, `MovOpc`, `OrSaveExecOpc`, `XorOpc`, and `WQMOpc`.
- Configuration logic: the `constexpr` constructor switches every register/opcode choice on `IsWave32`; `LaneMaskConstants32` and `LaneMaskConstants64` are prebuilt instances, and `LaneMaskConstants::get(const GCNSubtarget &ST)` dispatches by `ST.getWavefrontSize()`.
- Dependencies: depends on `GCNSubtarget.h` and LLVM `Register`; opcode/register enumerants come from AMDGPU target definitions referenced through the `AMDGPU::` namespace.
- Integration role: provides a compact single-source mapping for passes or lowering code that need to manipulate EXEC/VCC or emit lane-mask operations without duplicating wave-size conditionals.
- Risks: correctness depends on wavefront size being exactly 32 or 64; the `assert` protects debug builds only. Any newly introduced lane-mask opcode family must be added here or downstream code may silently keep using incomplete wave-size mappings.
- Study notes: this file is best read as target constants rather than logic. When studying EXEC/VCC manipulation in other AMDGPU passes, check whether they should be using `LaneMaskConstants::get` instead of open-coding wave32/wave64 opcode selection.

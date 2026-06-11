# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/EvergreenInstructions.td

Source group: `group-006447-a3ae4481e301`
Grouped report: `Docs/researches/groups/group-006447-a3ae4481e301_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/EvergreenInstructions.td`
- Purpose: TableGen definitions for legacy R600/Evergreen/Cayman-era instructions. It covers RAT memory ops, VTX reads, LDS atomics/loads/stores, ALU bitfield ops, export patterns, and control-flow clauses for VLIW GPUs predating GCN.
- Core structure and important symbols:
  - Predicates `isEG` and `isEGorCayman` partition Evergreen-only vs Evergreen/Cayman-shared instruction sets.
  - RAT classes (`CF_MEM_RAT`, `CF_MEM_RAT_CACHELESS`, `RAT_ATOMIC`) define global memory/atomic ops; patterns map older global atomic SDNodes to RAT instructions.
  - `VTX_READ_*_eg` defines typed fetches for parameter/constant/global memory spaces with fixed formats and fetch counts.
  - `R600_LDS*` classes define LDS instructions with explicit low-level word packing and operand forms (`1A`, `1A1D`, `1A2D`, return/no-return).
  - ALU features include `BFE_UINT_eg`, `BFE_INT_eg`, `BFI_INT_eg`, `BFM_INT_eg`, `MULADD_UINT24_eg`, `BIT_ALIGN_INT_eg`, and conversion ops; many have hand-written DAG combines/patterns for idioms like masks, `fcopysign`, SHA-256 functions, and truncation workarounds.
- Dependencies and integration role:
  - Depends on the older R600 backend hierarchy (`InstR600`, `R600_*` word encoders, `EG_CF_RAT`, `VTX_READ`, export helpers, AMDGPU-specific SDNodes).
  - Encodes both binary layout and selection logic for the pre-GCN AMDGPU backend, including custom inserter requirements and hazard-related constraints.
- Risks and sharp edges:
  - Many patterns are workaround-driven, e.g. `FLT_TO_INT_eg`/`FLT_TO_UINT_eg` force `TRUNC`, and `VTX_READ_32_eg` adds a register constraint to avoid observed hangs.
  - LDS/RAT instructions use custom inserters and nontrivial subregister packing; correctness depends on backend-specific lowering conventions not visible here.
  - This file mixes architecture-specific encoding with performance/bug workaround patterns, so semantic intent is not always obvious from mnemonics alone.
- Study notes:
  - Separate the file mentally into subsystems: RAT/global atomics, vertex fetch, LDS, ALU/bitfield idioms, export/CF.
  - For modern AMDGPU work, this is mostly historical/legacy backend coverage, but it is still ABI-relevant for old code generation and disassembly support.

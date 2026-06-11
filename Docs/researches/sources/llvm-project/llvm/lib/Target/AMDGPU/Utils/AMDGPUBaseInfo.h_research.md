# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUBaseInfo.h

Source group: `group-006465-da5d1a993a45`
Grouped report: `Docs/researches/groups/group-006465-da5d1a993a45_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUBaseInfo.h`
Purpose: public declaration surface for AMDGPU base-info utilities. It defines the backend-facing API for resource calculations, instruction classification, encoding helpers, metadata parsing helpers, and target feature predicates implemented mostly in `AMDGPUBaseInfo.cpp`.

- Important API clusters are clearly visible: HSA code object helpers, `IsaInfo` occupancy/register APIs, MIMG/MUBUF/MTBUF/table-driven opcode lookup, VOPD modeling classes, waitcnt/depctr encoding APIs, PAL/MTBUF/SendMsg helpers, literal/operand utilities, and feature predicates (`isGFX*`, `has*`).
- `AMDGPUTargetID` is the main target-id abstraction. It stores xnack/sramecc state, can parse both feature strings and target-id strings, and prints canonical target IDs. This is frontend/driver integration surface, not just an internal convenience.
- The header exposes template helpers `EncodingField` and `EncodingFields`, plus `Hwreg` encoders, providing reusable bitfield encoding/decoding infrastructure for hardware register immediates.
- `VOPD` declarations are structurally important: `ComponentProps`, `ComponentLayout`, `ComponentInfo`, and `InstInfo` define the contract used to reason about operand mapping and validation for dual-issued instructions.
- Several APIs are annotated `LLVM_READONLY`/`LLVM_READNONE`, signaling they are expected to be pure query helpers and are safe for aggressive reuse.
- Integration role: this header is the shared contract across AMDGPU backend components. It centralizes feature/ISA policy so passes, asm parsers, streamers, and MC utilities do not each re-encode generation logic.
- Risks: the surface is very broad, mixing high-level policy, low-level bit encodings, and assembler conveniences. Some declarations visible here are not defined in the shown subset (`getIntegerAttribute`, `getSOPPWithRelaxation`, `hasDynamicVGPR`, `isLegalSMRDImmOffset`, `isInvalidSingleUse*`), so consumers depend on definitions outside this prompt.
- Study notes: use the namespace structure as the map. `IsaInfo`, `VOPD`, `DepCtr`, `Exp`, `MTBUFFormat`, and `SendMsg` are the main conceptual groupings; the many standalone `isGFX*`/`has*` helpers are thin policy probes.

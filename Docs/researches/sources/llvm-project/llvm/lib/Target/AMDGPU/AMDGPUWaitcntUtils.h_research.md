# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitcntUtils.h

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUWaitcntUtils.h`
- **Purpose:** Declares symbolic wait-counter types plus the `Waitcnt` helper value object.
- **Important symbols/configuration:** `InstCounterType` spans legacy counters (`LOAD_CNT`, `DS_CNT`, `EXP_CNT`, `STORE_CNT`) and gfx12+/expert counters (`SAMPLE_CNT`, `BVH_CNT`, `KM_CNT`, `X_CNT`, `ASYNC_CNT`, `VA_VDST`, `VM_VSRC`). `Waitcnt` stores all counters, supports “don’t care” via `~0u`, combines waits by per-counter min, and exposes queries like `hasWaitDepctr()`.
- **Dependencies:** Uses LLVM enum iteration support, debug/raw_ostream, and target parser `IsaVersion`.
- **Integration role:** Canonical in-memory representation for `s_waitcnt`/related wait instructions across multiple ISA generations.
- **Risks:** The type allows counters that may be meaningless on some generations; callers must know whether they are in pre-gfx12 or gfx12+ mode. `combined()` assumes both operands target the same counter model.
- **Study notes:** Useful abstraction boundary: most code should manipulate `Waitcnt` semantically rather than raw encoded immediates.

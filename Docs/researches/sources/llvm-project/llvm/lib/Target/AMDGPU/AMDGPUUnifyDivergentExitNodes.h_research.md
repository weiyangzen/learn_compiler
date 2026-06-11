# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUnifyDivergentExitNodes.h

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUnifyDivergentExitNodes.h`
- **Purpose:** Declares the new-pass-manager wrapper for divergent-exit unification.
- **Important symbols/configuration:** `AMDGPUUnifyDivergentExitNodesPass` with `run(Function &, FunctionAnalysisManager &)`.
- **Dependencies:** Depends only on `AMDGPU.h` for pass mixin support in this snippet.
- **Integration role:** Thin NPM entry point; real logic is in the `.cpp`.
- **Risks:** None visible in the header.
- **Study notes:** Minimal declaration file.

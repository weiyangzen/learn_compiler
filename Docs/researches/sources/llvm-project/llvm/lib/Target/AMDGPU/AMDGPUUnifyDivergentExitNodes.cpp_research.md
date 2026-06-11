# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUnifyDivergentExitNodes.cpp

Source group: `group-006444-8937f18c1b81`
Grouped report: `Docs/researches/groups/group-006444-8937f18c1b81_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUUnifyDivergentExitNodes.cpp`
- **Purpose:** Specialized exit-node unification pass for AMDGPU, designed to make structurization tractable without collapsing uniformly reached exits unnecessarily.
- **Important symbols/configuration:** `AMDGPUUnifyDivergentExitNodesImpl::run`, `isUniformlyReached`, `unifyReturnBlockSet`, `createDummyReturnBlock`, and `handleNBranch`. The pass inspects postdominator roots and `UniformityInfo` to decide whether exits are divergent.
- **Dependencies:** Uses dominator/postdominator trees, uniformity analysis, `TargetTransformInfo`, CFG simplification utilities, and `amdgcn_unreachable` intrinsic generation.
- **Integration role:** Runs before `StructurizeCFG` in both legacy and NPM AMDGPU pipelines. It rewrites multiple returns/unreachables/loop-exit shapes into a form the structurizer and control-flow annotator can handle.
- **Risks:** Transforming `unreachable` into a return with `poison` return value plus `amdgcn_unreachable` is semantically delicate but necessary for structurizer limitations. CFG and dominator preservation are only partial; comments note missing PDT preservation. The pass currently unifies all exits once any divergent exit exists, which is broader than ideal.
- **Study notes:** The motivating constraint is backend structurization, not generic CFG normalization. Pay attention to how infinite loops and `callbr`/conditional exits get dummy return edges.

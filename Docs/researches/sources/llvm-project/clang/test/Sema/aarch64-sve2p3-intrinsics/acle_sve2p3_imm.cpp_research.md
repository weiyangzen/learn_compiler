# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3_imm.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3_imm.cpp`
Immediate-validation test for SVE2.3 narrowing and dot-lane additions. It checks range and constness for `svqshrn*`, `svqshrun*`, `svqrshrn*`, `svqrshrun*` `_x2` forms and lane bounds for `svdot_lane_*` over 8-bit inputs. Integration point is Clang’s constant-expression and intrinsic-specific immediate tables; risk is the malformed `}}}}` endings in some regex comments, which make this file worth double-checking when editing.

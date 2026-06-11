# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiFrameLowering.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiFrameLowering.h`
- Purpose: declaration of Lanai-specific `TargetFrameLowering`.
- Important symbols/config: stack grows down, 8-byte alignment, forced frame-pointer use via `hasFPImpl()`.
- Dependencies/integration: implementation lives in `.cpp`; used by subtarget/target machine setup.
- Risks/study notes: always returning `true` for frame-pointer use simplifies backend assumptions but constrains optimization.

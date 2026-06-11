# Research: sources/llvm-project/clang/tools/offload-arch/AMDGPUArchByKFD.cpp

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/offload-arch/AMDGPUArchByKFD.cpp`
- Purpose: detects AMD GPUs on Linux by reading KFD sysfs topology instead of HIP.
- Important symbols/config: scans `/sys/devices/virtual/kfd/kfd/topology/nodes`, parses per-node `properties`, extracts `gfx_target_version`, and prints `gfx<major><minor><step>` names in node order.
- Dependencies/integration/risk: depends only on filesystem/path/memory-buffer helpers; used as the preferred AMD path on non-Windows before HIP fallback. Risk is environmental fragility: hard-coded sysfs layout, no ROCm visibility filtering, and strict parse failure behavior.

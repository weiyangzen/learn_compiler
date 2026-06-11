# Research: sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/CMakeLists.txt

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/IntelJITProfiling/CMakeLists.txt`
- Purpose: build definition for the Intel JIT profiling support library and bundled ITT sources.
- Important configuration: can clone `https://github.com/intel/ittapi.git`, checks out `v3.18.12`, includes `ittapi/include`, builds `jitprofiling.c` plus `ittnotify_static.c`, and links pthread/dl-related libraries where needed.
- Integration role: vendors the profiling runtime needed by Intel VTune listener code.
- Risks: build is network- and git-dependent if `ittapi` is absent; it mutates the source checkout during configure with `execute_process`, which is unusual for reproducible/offline builds.

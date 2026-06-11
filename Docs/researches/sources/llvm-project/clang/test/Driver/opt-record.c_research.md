# Research: sources/llvm-project/clang/test/Driver/opt-record.c

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/opt-record.c`
Exercises optimization-record output naming and pass-through. It checks default `.opt.yaml` naming, explicit `-foptimization-record-file`, `-foptimization-record-passes`, custom formats, CUDA device-side naming, LTO plugin propagation (`-plugin-opt=opt-remarks-*` and `-pass-remarks*`), and `-dumpdir` effects; dependencies include CUDA test inputs, lld/gold tool setups, and exact `-###` linker/cc1 argv matching. Integration role is high: it binds front-end flags to cc1 remark emission and to linker-plugin remark files during LTO; risk is that filenames and plugin option formatting are intentionally exact and easy to regress.

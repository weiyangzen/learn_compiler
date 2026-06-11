# Research: sources/llvm-project/clang/lib/Interpreter/DeviceOffload.h

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Interpreter/DeviceOffload.h`
- Purpose: declares the CUDA device incremental parser/offload helper class.
- Important symbols/configuration: `IncrementalCUDADeviceParser` extends `IncrementalParser` with `GeneratePTX`, `GenerateFatbinary`, `SMVersion`, `PTXCode`, `FatbinContent`, in-memory `VFS`, host `CodeGenOptions`, and device `TargetOptions`.
- Dependencies: incremental parser infrastructure plus LLVM VFS/filesystem support.
- Integration role: shared declaration for the device-offload implementation and the interpreter’s CUDA creation path.
- Risks/study notes: `CodeGenOpts` is held by reference intentionally, so lifetime must follow the host compiler instance.

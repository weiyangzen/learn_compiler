# Research: sources/llvm-project/llvm/include/llvm/Support/Windows/WindowsSupport.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/Windows/WindowsSupport.h`
Windows portability wrapper around `windows.h`; it hard-sets `_WIN32_WINNT` to Windows 7 (`0x0601`), enables `WIN32_LEAN_AND_MEAN`, and forces `NOMINMAX`, so include order and macro side effects matter. Key symbols are OS-version probes, `MakeErrMsg`/`ReportLastErrorFatal`, `ScopedHandle<HandleTraits>` plus Win32 handle trait specializations, `c_str(SmallVectorImpl<T>&)` for nul-termination, FILETIME/time-point conversion helpers, and UTF-8/UTF-16 path and argv helpers under `llvm::sys::windows`. Integration role is “the one safe Win32 include” for LLVM support code; risks are Windows-only ABI assumptions, differing invalid-handle sentinels across handle types, and the deliberate global minimum-OS policy affecting every includer.

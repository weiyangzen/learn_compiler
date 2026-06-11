# Research: sources/llvm-project/llvm/lib/Support/Unix/Path.inc

Source group: `group-006391-1cfcfd1bd261`
Grouped report: `Docs/researches/groups/group-006391-1cfcfd1bd261_research.md`

## `sources/llvm-project/llvm/lib/Support/Unix/Path.inc`
- Purpose: large Unix implementation of LLVM filesystem/path APIs: executable discovery, cwd, file creation/removal, stat/status, mapping, directory iteration, path expansion, temp/config/cache dirs, and some platform-optimized copy behavior.
- Important symbols/config: `getMainExecutable`, `current_path`, `create_*`, `remove`, `is_local`, `openFile`, `mapped_file_region`, `directory_iterator_*`, `real_path`, `readlink`, `path::{home_directory,user_config_directory,cache_directory,system_temp_directory}`; many OS feature macros (`STATVFS`, `F_GETPATH`, `TRY_PROC_SELF_FD`, Apple/AIX/MVS branches).
- Dependencies: heavy POSIX surface (`stat`, `statvfs/statfs`, `open`, `fcntl`, `mmap`, `readdir`, `readlink`, `chmod`, `futimens`, `madvise`, etc.), plus LLVM sandbox hooks and path/Twine/file-status abstractions.
- Integration role: this is the main Unix backend for `llvm::sys::fs` and `llvm::sys::path`, so many higher-level tools transitively depend on it.
- Risks: behavior varies materially by platform; many APIs treat special files conservatively; `remove_directories_impl` is recursive; open/realpath logic depends on procfs or OS-specific facilities; MVS text/binary tagging is subtle and easy to regress.
- Study note: the file is a portability map more than a single algorithmic unit; study by feature cluster rather than top-to-bottom.

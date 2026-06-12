# Research: sources/icecream/daemon/environment.cpp

## Purpose
This daemon-side file manages the lifecycle of compiler environments: cleaning the cache, listing installed environments, spawning native environment creation, installing streamed archives into target directories, removing environments, entering chrooted environments, and verifying that an installed environment is runnable.

## Important APIs/Data Structures
Key exported functions are `cleanup_cache()`, `available_environments()`, `start_create_env()`, `finish_create_env()`, `start_install_environment()`, `finalize_install_environment()`, `remove_environment_files()`, `remove_native_environment_files()`, `chdir_to_environment()`, and `verify_env()`. Supporting helpers include recursive directory walkers like `sumup_dir()` and `cleanup_directory()`, process wrapper `exec_and_wait()`, and libarchive-based `copy_data()`.

## Control Flow
The file has three major flows. Native environment creation builds a `native/` directory, forks, drops privileges if needed, runs `icecc --build-native`, and returns the produced archive name and size through a pipe; remote environment installation validates the requested name, creates target directories, reads the first `FILE_CHUNK` from the client, forks a child that streams the archive through libarchive into the target directory, and then finalizes permissions like sticky `/tmp`; verification forks again, chroots into the environment, executes `bin/true`, and reports success back to the caller.

## Dependencies
This unit depends on `environment.h`, `comm.h`, `exitcode.h`, `util.h`, `logging.h`, and `archive.h`/`archive_entry.h`. It also relies on POSIX filesystem, privilege, process, and signal APIs, with optional behavior changes when `HAVE_LIBCAP_NG` is defined.

## Integration Points
The daemon uses this file to satisfy client requests for native environments and to install environments transferred during remote compilation setup. It is directly coupled to `client/icecc-create-env.in` through the spawned `icecc --build-native` command, to Icecream protocol messaging through `MsgChannel` and `FileChunkMsg`, and to runtime sandboxing through `chroot`.

## Risks
This is a security-sensitive surface because it unpacks archives, changes ownership, may chroot as root, and accepts environment names from remote peers. The code validates names and privilege transitions, but archive extraction and recursive filesystem cleanup remain high-risk areas where path traversal, permission mistakes, or partial-install races would be especially damaging.

## Test/Build Signals
The code emits explicit logging around environment creation, installation, archive extraction errors, permission problems, and verification failures. Build-wise, successful compilation requires libarchive support detected in `configure.ac`, and runtime health is signaled by successful `bin/true` execution inside an installed environment.

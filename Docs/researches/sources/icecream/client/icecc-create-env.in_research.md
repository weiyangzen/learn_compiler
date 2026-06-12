# Research: sources/icecream/client/icecc-create-env.in

## Purpose
This shell script builds a relocatable compiler environment tarball for Icecream remote builds. It discovers the real compiler binaries, gathers dependent executables and shared libraries, normalizes installation paths into a `/usr/...` layout, and emits a content-addressed archive name based on an MD5 of the packaged files.

## Important APIs/Data Structures
`target_files` accumulates `install_path=source_path` mappings for files to package, while `add_file_duplicates` short-circuits repeated additions. The main helpers are `add_file()` for recursive dependency discovery, `search_addfile()` for compiler-reported helper binaries, path canonicalizers such as `resolve_path()` and `convert_path_cdup()`, and `usage()` for CLI help.

## Control Flow
Argument parsing supports legacy `--gcc/--clang` forms and a modern single-compiler entry that probes the tool with preprocessing output to distinguish GCC from Clang. After validating executables and optional compression settings, the script creates a temp tree, seeds it with `/bin/true`, compiler binaries, helper tools, dynamic loader state, extra files, and platform-specific runtime bits; then it strips or copies payloads into the temp tree, optionally runs `ldconfig -r`, computes a deterministic MD5 over sorted packaged files, creates `tar | <compressor>` output, and writes the final tarball name to fd 5 for callers such as the daemon.

## Dependencies
The script depends heavily on Unix userland: `uname`, `file`, `ldd` or `otool`, `objdump`, `tar`, `cp`, `mkdir`, `mktemp`, `sed`, `sort`, `objcopy`, and one of `md5sum`/`md5`. It also assumes compiler-specific discovery options like `-print-prog-name`, `-print-file-name`, GCC `-v` output parsing, and Clang/GCC preprocessing probes.

## Integration Points
`icecc --build-native` and daemon-side environment creation rely on this script as the authoritative environment packager. It embeds `@PKGLIBEXECDIR@/compilerwrapper` when Clang compatibility with older remotes is needed, honors `ICECC_ENV_COMPRESSION` and `--addfile`, and emits tarballs whose basename is later used as the environment version exchanged over Icecream protocol messages.

## Risks
The script performs extensive output scraping from `ldd`, `otool`, compiler probes, and `file`, so distro- or toolchain-specific format changes can silently break dependency capture. It also trusts external binaries and shell word splitting more than modern hardened scripts typically would, making unusual filenames, spaces, or missing helper tools likely failure points.

## Test/Build Signals
The script has explicit validation branches for executable existence, binary MIME type checks, compression program availability, and archive creation failure paths. Its test-oriented signals include `ICECC_TESTS` altering xz compression behavior, fd 5 output for callers waiting on the produced archive name, and the inclusion of `/bin/true` specifically so later environment verification can execute inside the packaged root.

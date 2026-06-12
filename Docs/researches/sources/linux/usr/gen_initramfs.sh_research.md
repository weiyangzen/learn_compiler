# Research: sources/linux/usr/gen_initramfs.sh

## Purpose
Shell front-end that converts initramfs source directories or list files into a generated cpio list and invokes `usr/gen_init_cpio`.

## Important APIs/data structures
Functions include `filetype`, `parse`, `dir_filelist`, `input_file`, UID/GID mapping, dependency-list generation, and date handling.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Options are processed sequentially, source files/directories are expanded into a temporary cpio list, dependencies are optionally recorded, then `usr/gen_init_cpio` creates the archive/output.

## Dependencies
Requires POSIX shell utilities including `find`, `sort`, `sed`, `readlink`, `date`, `mktemp`, and the built `usr/gen_init_cpio` binary.

## Integration points
Called by `usr/Makefile` as the main initramfs generation step.

## Risks
Source paths beginning with `-` are rejected unless prefixed; UID/GID remapping is stateful across sources; shell quoting around unusual filenames is a common fragility.

## Test/build signals
Run with `-l` and a small directory source, then check the dependency file and cpio archive output.

# Research: sources/linux/kernel/gen_kheaders.sh

## Purpose
Generates the compressed kernel header archive used by `CONFIG_IKHEADERS`. It packages selected source and generated object-tree headers into a reproducible tar.xz archive and emits a dependency file for the build system.

## Important APIs/data structures
Script inputs are `tarfile`, `srclist`, `objlist`, and `timestamp`; environment dependencies include `srctree`, `TAR`, and `XZ`. It derives `tmpdir` beside the target archive and writes a make dependency file named `.<tarfile basename>.d`.

## Control flow
The script writes dependency rules from the source and object header lists, excluding `include/generated/autoconf.h` from one generated dependency expansion. It recreates a temporary directory, copies source-tree files with paths stripped relative to `srctree`, copies object-tree files, strips non-SPDX block comments from copied files with parallel Perl invocations, then creates a sorted, owner-normalized xz-compressed tar archive and removes the temporary directory.

## Dependencies
Depends on POSIX shell behavior, `set -e`, tar supporting `--mtime`, `--sort`, owner/group/mode options, xz compression through `-I`, `find`, `xargs`, `sed`, and Perl.

## Integration points
Invoked by kernel build rules for in-kernel headers. The generated dependency file integrates with make rebuild logic, while the archive is consumed by code exposing kernel headers to users.

## Risks
Temporary directory naming is deterministic under the target directory, so concurrent generation for the same output would collide. The Perl comment stripper is broad and preserves only block comments containing SPDX. Correct path stripping depends on `srctree` matching list entries exactly.

## Test/build signals
Build signals are creation of the `.tar.xz` and `.d` files, deterministic archive metadata when `timestamp` is supplied, no `set -e` failure from missing listed files, and extracted headers retaining SPDX notices while omitting ordinary block comments.

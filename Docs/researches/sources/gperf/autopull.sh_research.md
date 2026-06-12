# Research: sources/gperf/autopull.sh

## Purpose
`autopull.sh` is a thin convenience wrapper for fetching omitted dependency content, primarily the `gnulib` checkout, before running `autogen.sh`.

## Important APIs/Data Structures
The only public option is `--one-time`, which maps to `git clone --depth 1` behavior through the `shallow` variable.
Internally the script delegates all dependency logic to `./gitsub.sh pull`.

## Control Flow
The script parses the optional `--one-time` flag, translates it into `--depth 1`, invokes `./gitsub.sh pull $shallow`, exits on failure, and prints a post-step hint to run `./autogen.sh`.

## Dependencies
It depends on a POSIX shell, the sibling `gitsub.sh` script, network access for git operations, and a correctly configured `.gitmodules` file.

## Integration Points
This script is the prescribed precursor for `autogen.sh` when the working tree does not already have the omitted dependency directories.
The shallow clone option is an optimization for disposable one-build trees.

## Risks
Because the script is a wrapper, all substantive failure modes are inherited from `gitsub.sh`: missing git, bad `.gitmodules` metadata, network issues, or incompatible local directory state.
The shallow-clone mode is intentionally optimized for throwaway use and may be a poor fit for iterative dependency development.

## Test/Build Signals
A successful return from `./gitsub.sh pull` is the only real success signal.
The script’s final message indicates the expected next stage in the bootstrap pipeline rather than performing any local verification itself.

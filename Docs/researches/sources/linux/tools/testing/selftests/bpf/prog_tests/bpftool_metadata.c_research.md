# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpftool_metadata.c

## Purpose

This file tests bpftool's display of BPF program metadata stored in `.rodata` metadata maps. It verifies both default text output and JSON output for programs that use or do not use the metadata values.

## Important APIs/data structures

- BPF object files: `metadata_used.bpf.o` and `metadata_unused.bpf.o`.
- bpffs paths: `/sys/fs/bpf/test_metadata/used` and `/sys/fs/bpf/test_metadata/unused`.
- Metadata map name: `metadata.rodata`.
- `struct test_desc` records subtest name, object file, pin path, expected text tokens, expected JSON tokens, and metadata map name.
- Helpers: `run_bpftool_command()`, `get_bpftool_command_output()`, and local `check_metadata()`.

## Control flow

`test_bpftool_metadata()` iterates over the two descriptors. For each selected subtest, `setup()` creates the bpffs directory, `run_test()` loads the BPF object with `bpftool prog load`, checks `bpftool prog show pinned <path>` output for expected text metadata tokens, checks `bpftool prog -j show pinned <path>` output for expected JSON metadata, and verifies the metadata map is accessible with `bpftool map show name metadata.rodata`. `cleanup()` unlinks the pinned program and removes the directory.

## Dependencies

The file depends on `bpftool_helpers.h`, `test_progs.h`, bpffs, bpftool command execution, and the two metadata BPF object files. It assumes bpftool emits stable text and JSON fragments for metadata.

## Integration points

The exported entrypoint is `test_bpftool_metadata()`. It integrates selftests with bpftool as an external command-line interface and validates metadata visibility through pinned program inspection and map discovery.

## Risks

The expected output checks are substring based and can be sensitive to bpftool formatting changes, especially JSON compaction or text rendering. The setup uses a fixed bpffs directory and does not tolerate pre-existing state. Cleanup runs only after successful setup path selection, so interrupted runs may leave pinned objects behind.

## Test/build signals

Build success requires the helper headers and metadata object files. Runtime success requires bpffs directory creation, successful program loads, expected text and JSON metadata tokens in bpftool output, metadata map visibility by name, and cleanup of pinned paths.

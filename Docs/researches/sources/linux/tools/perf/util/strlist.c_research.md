# Research: sources/linux/tools/perf/util/strlist.c

## Purpose

`strlist.c` implements a sorted unique string list backed by perf's generic red-black-tree list abstraction. It can parse comma-separated lists, load entries from files, and optionally treat entries as filenames relative to a substitution directory.

## Important APIs and Data Structures

Public APIs include `strlist__new()`, `strlist__delete()`, `strlist__add()`, `strlist__load()`, `strlist__remove()`, `strlist__find()`, and `strlist__entry()`. Private rblist callbacks allocate `struct str_node`, free it, and compare entries with `strcmp()`.

## Control Flow

Creation initializes the embedded `rblist`, installs callbacks, records `file_only`, and parses an optional list. Parsing splits on commas, treats `file://path` as a file of entries, tries `dirname/entry` when a substitution directory is configured, and either loads the file or adds the literal entry. File loading reads lines, strips the trailing byte, and inserts each entry into the rblist.

## Dependencies

The implementation depends on `strlist.h`, perf `rblist`, errno, stdio, stdlib, string, unistd `access()`, and Linux zalloc helpers.

## Integration Points

Sort elision and symbol/DSO/comm filtering use `strlist` instances to store user-specified filters. The `file://` and substitution-directory support lets option parsing accept either direct comma lists or files containing entries.

## Risks

`strlist__parse_list()` returns immediately on an entry error without freeing its duplicated list string. `strlist__load()` always removes the last byte of each line, so a final line without newline loses its last character. `strlist__new()` frees only the `struct strlist` on parse failure and does not call `rblist__delete()` for entries already inserted. Entries are sorted and unique according to rblist behavior, not insertion order.

## Test and Build Signals

Signals include adding/finding/removing entries, iteration order, duplicate handling, comma-list parsing, `file://` loading, dirname substitution, `file_only` rejection, missing-file errno propagation, no-newline final line behavior, and leak checks on parse failure.

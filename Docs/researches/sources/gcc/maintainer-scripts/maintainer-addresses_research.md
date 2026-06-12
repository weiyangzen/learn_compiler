# Research: sources/gcc/maintainer-scripts/maintainer-addresses

**Purpose**

- Extracts maintainer email addresses from a GCC `MAINTAINERS` file for batch mail or administrative use.
- Filters out a small omit-list of addresses that should not be included.

**Important APIs/data structures**

- Single Perl variable `$OMIT` contains the exclusion regex.
- Input contract: exactly one existing file path passed on the command line.
- Uses one regex capture `([\w\d.+-]+@[\w\d.-]+)` per input line.

**Control flow**

- Verifies one readable argument was passed.
- Streams the input file line by line, prints the first email-like token on each line unless it matches the omit regex.

**Dependencies**

- Requires Perl with taint mode enabled (`-T`).
- Depends on GCC's `MAINTAINERS` file preserving a simple line-oriented address format.

**Integration points**

- Meant as a small maintainer utility; it does not touch build outputs or source files.

**Risks**

- Captures only the first address per line and may miss unusual address formatting.
- The omit list is hard-coded and small; policy changes require editing the script.

**Test/build signals**

- Success is simply a newline-separated list of email addresses on stdout.
- Failures are limited to bad invocation or unexpected file formatting.

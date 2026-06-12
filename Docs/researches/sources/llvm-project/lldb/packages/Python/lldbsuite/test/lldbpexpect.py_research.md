# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/lldbpexpect.py

## Purpose
This module provides a `pexpect`-based base class for tests that need to interact with the LLDB command-line UI through a pseudo-terminal instead of only the SB API. It is categorized and skipped for unsupported environments.

## Important APIs/Data Structures
- `PExpectTest` subclasses `TestBase`, sets `NO_DEBUG_INFO_TESTCASE = True`, `PROMPT = "(lldb) "`, and default `TIMEOUT = 60`.
- Class decorators skip remote and Windows runs and add the `pexpect` category.
- `launch()` constructs the LLDB command line, sets terminal-like environment variables, spawns `pexpect.spawn`, waits for setup commands and optional target creation, and stores the child in `self.child`.
- `expect(cmd, substrs=None)` sends one command, checks expected substrings, and waits for the prompt.
- `quit(gracefully=True)` closes the child process.
- `cursor_forward_escape_seq(chars_to_move)` returns a terminal cursor-forward escape sequence as bytes.

## Control Flow
Tests call `launch()` with optional executable, extra arguments, terminal dimensions, wrapper command, post-spawn hook, encoding, and color behavior. The method prepends `lldbtest_config.lldbExec --no-lldbinit`, adds `-O` setup commands from `TestBase.setUpCommands()`, configures `TERM=vt100` and isolated `HOME`, spawns LLDB, then synchronizes on prompts and echoed setup commands. Later test commands are sent with `expect()`, and teardown is handled either explicitly by `quit()` or by `TestBase.deletePexpectChild()`.

## Dependencies
The file imports `os`, `sys`, `lldb`, `.lldbtest`, `.lldbutil`, `lldbsuite.test.decorators`, `lldbtest_config`, and the external `pexpect` package imported lazily inside `launch()`.

## Integration Points
It integrates CLI-level LLDB tests with the same setup-command and build-directory conventions as `TestBase`. Environment isolation through `HOME=self.getBuildDir()` avoids user LLDB configuration interference, while prompt synchronization makes tests deterministic.

## Risks
PTY tests are timing-sensitive and can fail under load. `expect()` asserts `substrs` is not a string because strings would be iterated character by character. Log output is incompatible with an explicit encoding, so trace behavior differs depending on parameters. The helper is disabled for Windows and remote platforms, limiting coverage.

## Test/Build Signals
Signals include successful prompt detection, echoed setup command handling, optional target creation output, expected substrings after each command, and clean child shutdown. Failures appear as pexpect timeouts, EOF, missing prompts, or substring mismatch.

# Research: sources/llvm-project/lldb/test/API/commands/memory/read/TestMemoryRead.py

## Purpose

Test the 'memory read' command. It belongs to the LLDB API test suite and narrows coverage to the `read` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `MemoryReadTestCase(TestBase)`.
- Test/helper methods: `build_run_stop`, `test_memory_read_c_string`, `test_memory_read_instruction_decode_failure`, `test_memory_read`, `test_memory_read_file`, `test_memory_read_repeat`.
- Decorators and categories: none found.
- LLDB/test calls used heavily: `self.expect`, `self.runCmd`, `self.assertEqual`, `expected_bytes`, `self.build_run_stop`, `int`, `splitlines`, `check_file_content`, `cmd.format`, `format`.
- Assertions/check helpers: `self.assertRegex`, `self.assertGreater`, `self.assertEqual`, `self.assertTrue`.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.lldbutil`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `"abcdefg"`, `"ab"`, `memory read --format instruction `&my_insns[0]` `&my_insns[3]``, `failed to decode instructions at`, `memory read -f d -c 1 `&argc``, `memory read --format uint32_t[] --size 4 --count 4 `&argc``, `memory read --format char[] --size 7 --count 1 `&my_string``, `abcdefg`, `memory read --format 'hex float' --size 16 `&argc``, `unsupported byte size (16) for hex float format`.
- Integrated with the LLDB API test runner, which discovers `TestBase` subclasses and invokes methods named `test*`.
- Build artifacts are resolved through harness helpers such as `getBuildArtifact`, `createTestTarget`, or `run_to_source_breakpoint` when present.

## Risks

- String-matched command output can become brittle if LLDB wording changes while behavior remains correct.
- Expression and frame tests depend on precise stop locations and variable availability in debug info.
- Decorator-gated tests may silently skip on unsupported architectures, OSes, remote configurations, or missing optional runtime support.
- Command-driven tests are sensitive to target setup ordering and to stale debugger state between tests.

## Test and Build Signals

- A passing signal is successful discovery and execution by the LLDB API test runner.
- Build signal: `self.build()` completes for the sibling fixture when the test needs an inferior.
- Runtime signal: every `expect`, `expect_expr`, or assertion observes the requested result values, substrings, errors, or child values.
- Skip/xfail decorators are part of the expected signal on unsupported targets and should be preserved when interpreting results.

# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/qdiscs/fifo.json

## Purpose

This file defines 16 tests for FIFO-style qdiscs: `bfifo`, `pfifo`, and `pfifo_head_drop`. It covers default creation, maximum and invalid handles, byte and packet limits, unsupported arguments, replacement, duplicate and nonexistent deletion behavior, invalid handle formatting on `prio`, double deletion, and head-drop enqueue behavior when limit is zero.

## Important APIs/Data Structures

The JSON array follows the tc-testing schema. Categories are mostly `qdisc/fifo`, with one `qdisc/pfifo_head_drop` case, and all entries require `nsPlugin`. Commands exercise `tc qdisc add|replace|del|show` on `$DUMMY`, using `bfifo`, `pfifo`, `pfifo_head_drop`, and one malformed `prio` command.

## Control Flow

Positive creation tests add a qdisc, verify output, and tear it down. Negative tests intentionally pass invalid handles, unsupported arguments, invalid limit formats, duplicates, nonexistent deletes, or malformed handles and expect nonzero exit codes. The head-drop case sets up traffic behavior to check enqueue semantics at limit zero.

## Dependencies

The tests require `tc`, `$DUMMY`, namespace setup, FIFO qdisc support, and output patterns for qdisc handles and limit values. Runtime packet behavior is needed for the `pfifo_head_drop` limit-zero case.

## Integration Points

The file validates simple queueing disciplines and generic qdisc lifecycle error handling. Because FIFO qdiscs are basic building blocks, these tests provide baseline coverage for parser and handle validation shared by more complex schedulers.

## Risks

The invalid handle and duplicate/delete cases guard against accepting malformed state or hiding lifecycle errors. The head-drop behavior can be sensitive to packet injection timing. Output changes for default limits or units may create false failures.

## Test/Build Signals

Passing results mean FIFO qdiscs accept valid configuration, reject malformed commands, and preserve expected enqueue behavior. Failures suggest parser validation regressions, changed default display, missing qdisc support, or runtime queue behavior changes.

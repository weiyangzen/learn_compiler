# Research: sources/linux/drivers/net/ipa/ipa_cmd.h

## Purpose

This header exposes the IPA immediate-command API to the rest of the driver. It defines command opcodes and declares validation, command-pool, command-builder, pipeline-clear, command-transaction, and command-init functions implemented in `ipa_cmd.c`.

## Important APIs/Data Structures

- `enum ipa_cmd_opcode` lists hardware immediate command opcodes for IPv4/IPv6 filter init, IPv4/IPv6 routing init, local header init, register write, packet init, DMA shared memory, packet tag status, and `IPA_CMD_NONE`.
- `ipa_cmd_table_init_valid()` validates table memory before command construction.
- `ipa_cmd_pool_init()` and `ipa_cmd_pool_exit()` manage command payload pools on the AP command TX GSI channel.
- Builder functions add table init, header init, register write, DMA shared memory, and pipeline clear commands to a `struct gsi_trans`.
- `ipa_cmd_pipeline_clear_count()` declares that pipeline clear needs four TREs, and `ipa_cmd_pipeline_clear_wait()` waits for completion.
- `ipa_cmd_trans_alloc()` allocates a command transaction for the AP command TX endpoint.
- `ipa_cmd_init()` validates command support during IPA initialization.

## Control Flow

The expected flow is to initialize command support with `ipa_cmd_init()`, initialize the command payload pool during GSI channel setup, allocate a command transaction with the required TRE count, add one or more commands, and commit the transaction through GSI transaction APIs. Pipeline clear is a specialized flow using the declared count, add helper, commit, and wait helper.

## Dependencies

The header includes Linux types and forward-declares `struct gsi_channel`, `struct gsi_trans`, `struct ipa`, and `struct ipa_mem`. It depends on callers understanding GSI transaction ownership and IPA memory descriptors without exposing command payload internals.

## Integration Points

IPA memory/table/resource/setup code uses these declarations to issue immediate commands. GSI channel initialization calls the pool functions for the command endpoint. `gsi_trans.h` includes this header so command TRE formatting can store typed opcodes in transactions.

## Risks

Callers must allocate enough TREs before adding commands, especially for pipeline clear. The opcode enum values are hardware ABI values and must not be renumbered. Command builders assume validated memory/register ranges, correct endpoint maps, and an initialized command payload pool. `IPA_CMD_NONE` is used as a data-transfer sentinel in transaction formatting, so treating it as a real command would be wrong.

## Test/Build Signals

Build signals include successful compilation of command users and transaction code that includes this header. Runtime signals include successful command pool setup, immediate-command transaction completion, route/filter/header initialization, DMA shared-memory command behavior, and pipeline clear completion using the four-command sequence.

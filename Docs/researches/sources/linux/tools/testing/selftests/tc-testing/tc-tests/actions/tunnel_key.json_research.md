# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/tunnel_key.json

## Purpose

`tunnel_key.json` defines tc-testing cases for the `tunnel_key` action. The file exercises creation, replacement, listing, flushing, and deletion of tunnel key actions, including VXLAN/Geneve-style metadata such as source and destination IPs, tunnel IDs, destination ports, checksum flags, Geneve options, cookies, indexes, and action control opcodes.

## Important APIs and Data Structures

- Test case objects use the tc-testing schema fields `id`, `name`, `category`, `plugins`, `setup`, `cmdUnderTest`, `expExitCode`, `verifyCmd`, `matchPattern`, `matchCount`, and `teardown`.
- The shared category is `actions/tunnel_key`; all cases require `nsPlugin`.
- The main command API is `$TC actions add|replace|list|flush|del action tunnel_key ...`.
- Tunnel parameters include `set`, `unset`, `src_ip`, `dst_ip`, `id`, `dst_port`, `csum`, `nocsum`, `nofrag`, `geneve_opts`, `index`, `cookie`, `no_percpu`, and control outcomes such as `pipe`, `pass`, `continue`, `reclassify`, `jump`, and `goto chain`.
- Verification relies on `actions list action tunnel_key` or `actions get action tunnel_key index N` plus regular expressions that match printed action order, key ID, endpoint addresses, optional port, checksum mode, index, cookie, Geneve options, and reference state.

## Control Flow

Each case starts from a clean action state by flushing `tunnel_key` actions in setup, with some setup commands accepting multiple exit codes so cleanup remains idempotent. Positive add cases install a `set` or `unset` action and then verify the specific rendered state. Negative add cases intentionally omit mandatory fields, use invalid addresses or oversized integers, pass unsupported parameters, or provide malformed Geneve options and expect nonzero exit codes with no matching installed state.

Replacement cases first create an indexed action, then run `$TC actions replace` and verify that the same index now renders with the new endpoint, port, checksum, cookie, or control state. List and flush cases create several indexed actions, inspect aggregate output, then validate that flushing removes the action set. Delete cases create an indexed action, delete by index, and verify either disappearance for the valid delete or persistence for an invalid index.

## Dependencies

The cases depend on the tc-testing runner expanding `$TC` and executing commands in a namespace from `nsPlugin`. They require tc support for the `tunnel_key` action and for printing action attributes in the expected textual format. Geneve option tests depend on parser and dump support for `geneve_opts`. Cookie and `no_percpu` checks depend on tc action infrastructure that accepts and displays those generic action attributes.

## Integration Points

This file integrates with the tc-testing action test harness through the `actions/tunnel_key` category and namespace plugin. It touches only action state, not qdisc or filter state, and uses `actions flush action tunnel_key` as its primary isolation boundary. The tests validate the user-facing `tc` action syntax and the kernel-facing action lifecycle through add, replace, get/list, flush, and delete operations.

## Risks

The regex checks are tightly coupled to tc dump text, including field order and spelling such as `key_id`, `csum`, `nocsum`, `geneve_opt[s]?`, and `no_percpu`. Some negative tests use a verification command that would match the rejected input if it were installed; this is intentional but makes the expected `matchCount` as important as the exit code. Boundary tests cover 32-bit indexes and IDs and 16-bit destination ports, so parser changes that alter overflow handling can change expected exit codes. Geneve option parsing is especially fragile because class, type, and data length validation are encoded in compact colon-separated strings.

## Test and Build Signals

Useful signals are successful JSON parsing, all 39 tunnel_key cases being discoverable by tc-testing, and command outcomes matching expected exit codes `0`, `1`, or `255`. Runtime success is indicated by exact `matchCount` results after each `verifyCmd`, idempotent setup/teardown flushes, correct rejection of missing or malformed parameters, and correct persistence or removal after replace, flush, and delete operations.

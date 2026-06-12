# Research: sources/linux/drivers/regulator/of_regulator.c

## Purpose

This file implements Device Tree parsing and lookup helpers for the regulator framework. It converts regulator DT properties into `regulator_init_data`, matches child nodes to regulator descriptors, resolves regulator supplies by phandle, validates coupled regulator metadata, and bulk-acquires all supplies described under a node.

## Important APIs and Data Structures

- `of_get_regulator_init_data()` allocates and fills `struct regulator_init_data` from a regulator node.
- `of_regulator_match()` matches DT child nodes to a driver-provided `struct of_regulator_match` array and stores parsed init data plus retained OF node references.
- `regulator_of_get_init_data()` locates a descriptor's matching child node, calls the optional descriptor `of_parse_cb`, and returns parsed init data plus the node.
- `of_regulator_dev_lookup()`, `of_regulator_get()`, and `of_regulator_get_optional()` resolve consumer supplies through OF phandles.
- `of_get_n_coupled()`, `of_check_coupling_data()`, and `of_parse_coupled_regulator()` implement coupled-regulator DT support.
- `of_regulator_bulk_get_all()` finds all `*-supply` properties on a node and acquires them as bulk consumers.

## Control Flow

Constraint parsing starts in `of_get_regulation_constraints()`, which reads voltage/current limits, load, boot/always-on flags, bypass/load permissions, ramp and settling times, active discharge, initial and allowed modes through `desc->of_map_mode`, coupled regulator spread limits, protection flags, notification limits, and suspend-state child nodes. Matching flows through `of_regulator_match()`, which clears match output fields, iterates child nodes, compares `regulator-compatible` or child name against match names, and parses init data for each match. Regulator lookup formats `<supply>-supply`, parses direct or recursively nested child phandles, finds a registered regulator device by OF node, and returns `-EPROBE_DEFER` if the node exists but the device has not registered yet.

## Dependencies

The helpers depend on OF core APIs, regulator internal lookup helpers from `internal.h`, `regulator_class`, and devres lifetime management. Many regulator drivers in this group rely on descriptor fields consumed here, including `of_match`, `regulators_node`, `of_match_full_name`, `of_map_mode`, and `of_parse_cb`.

## Integration Points

Provider drivers call these helpers indirectly via `devm_regulator_register()` or directly through `of_regulator_match()`. Consumer drivers use `of_regulator_get()` or `of_regulator_bulk_get_all()` to resolve supplies from DT. Coupled regulators rely on symmetrical `regulator-coupled-with` and `regulator-coupled-max-spread` properties parsed here.

## Risks

Mode parsing depends on provider-specific `of_map_mode`; missing callbacks only warn and leave mode masks unset. `of_check_coupling_data()` assumes parsed phandles are valid and returns false on asymmetric or inconsistent coupling, so partial DT mistakes can block coupled regulation. `of_regulator_match()` modifies the caller's match table in place and stores retained node references, so static shared match arrays need devres cleanup to avoid stale state between probes. `of_regulator_bulk_get_all()` uses a two-pass scan and ordinary `regulator_get()`, so any supply acquisition failure unwinds already acquired consumers and returns the first error.

## Test and Build Signals

Build should validate exported symbol users and regulator internal linkage. Unit or boot-time DT tests should cover basic constraints, suspend states, notification/protection limits, allowed modes with valid/invalid maps, deprecated `regulator-compatible`, `regulators_node` lookup, callback failure including `-EPROBE_DEFER`, supply lookup deferral, coupled regulator consistency, and bulk acquisition/unwind behavior.

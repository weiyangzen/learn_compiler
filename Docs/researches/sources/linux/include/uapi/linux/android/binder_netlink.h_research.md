# Research: sources/linux/include/uapi/linux/android/binder_netlink.h

## Purpose
`binder_netlink.h` defines the generated generic-netlink family for Binder reporting. It lets Binder publish structured report messages over a netlink multicast group.

## Important APIs/Data Structures
The family is named `binder` with version `1`. Report attributes include error, context, source pid/tid, target pid/tid, reply marker, flags, transaction code, and data size. `BINDER_CMD_REPORT` is the command, and `BINDER_MCGRP_REPORT` names the report multicast group.

## Control Flow
Kernel Binder reporting emits `BINDER_CMD_REPORT` messages with `BINDER_A_REPORT_*` attributes to subscribers of the report multicast group. Userspace netlink consumers parse attributes according to the generated enum limits.

## Dependencies
The header is generated from `Documentation/netlink/specs/binder.yaml` and has no includes.

## Integration Points
It integrates Binder diagnostics with YNL/generic-netlink tooling and monitoring agents.

## Risks
Because it is generated UAPI, manual edits would be overwritten and could diverge from the YAML spec. Attribute numbering must remain stable for netlink consumers.

## Test/Build Signals
Signals include YNL regeneration consistency, netlink family discovery, multicast subscription tests, and parser tests for report messages with optional attributes absent or present.

# Research: sources/linux/include/uapi/linux/dev_energymodel.h

## Purpose
This generated UAPI header defines the generic-netlink family for querying and receiving events about device energy model performance domains and performance tables.

## Important APIs/Data Structures
The family name is `dev-energymodel`, version `1`, with multicast group `event`. Enums define performance-state flags, performance-domain flags, nested attributes for performance domains, performance tables, and performance states, plus commands for getting domains/tables and reporting domain create/update/delete events.

## Control Flow
Userspace issues `GET_PERF_DOMAINS` or `GET_PERF_TABLE` commands and parses nested attributes for domain IDs, flags, CPU masks, performance, frequency, power, cost, and state flags. Event subscribers receive notifications when domains are created, updated, or deleted.

## Dependencies
The file is generated from `Documentation/netlink/specs/dev-energymodel.yaml` and depends on generic-netlink/YNL conventions outside the header.

## Integration Points
It integrates energy-aware scheduling visibility, device energy model providers, netlink/YNL-generated clients, and monitoring tools interested in performance-domain changes.

## Risks
Because it is generated, manual edits would be overwritten and can desynchronize from the YAML spec. Attribute numbering is ABI-sensitive. Power units may be microwatts or another scale depending on domain flags.

## Test/Build Signals
Build signals include generated clients compiling against the family constants. Runtime signals include successful YNL dumps of domains/tables and multicast events for domain lifecycle changes.

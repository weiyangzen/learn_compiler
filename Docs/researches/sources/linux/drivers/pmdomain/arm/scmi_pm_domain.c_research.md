# Research: sources/linux/drivers/pmdomain/arm/scmi_pm_domain.c

## Purpose
`scmi_pm_domain.c` exposes SCMI power protocol domains as generic PM domains.

## Important APIs/Data Structures
`struct scmi_pm_domain` stores a `generic_pm_domain`, SCMI protocol handle, firmware name, and domain ID. A file-scope `power_ops` pointer holds SCMI power protocol operations.

## Control Flow
Probe obtains SCMI power ops, queries domain count, allocates domain and onecell arrays, reads each domain's current state, re-sends an ON state to register OSPM ownership for domains already on, initializes genpd with power-on/off callbacks and `GENPD_FLAG_ACTIVE_WAKEUP`, and registers an OF onecell provider. Remove deletes the provider and removes each initialized domain.

## Dependencies
The driver depends on SCMI power protocol operations, generic PM-domain APIs, OF provider registration, and SCMI bus driver registration.

## Integration Points
SCMI core binds the driver for `SCMI_PROTOCOL_POWER`. Devices consume domains through the SCMI node's `power-domains` provider cells, and on/off requests translate to `SCMI_POWER_STATE_GENERIC_ON/OFF`.

## Risks
`power_ops` is global, which assumes one active operation table across instances. Domains whose state cannot be read are skipped but leave NULL holes in the onecell array. `pm_genpd_init()` return values are not checked in the loop. The explicit ON registration is needed for firmware accounting; removing it can let firmware turn off domains unexpectedly.

## Test/Build Signals
Build with `CONFIG_ARM_SCMI_POWER_DOMAIN`. Runtime tests should cover domain count query, skipped domains on state-get failure, ON-state ownership registration, onecell provider indexes, power on/off firmware calls, and remove cleanup of non-NULL domains.

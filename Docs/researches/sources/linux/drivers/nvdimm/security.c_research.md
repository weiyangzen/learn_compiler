# Research: sources/linux/drivers/nvdimm/security.c

## Purpose
`security.c` implements NVDIMM passphrase-based security operations: unlock, freeze, disable, update, erase, overwrite, and overwrite status polling.

## Important APIs/Data Structures
- Public entry points include `nvdimm_security_unlock()`, `nvdimm_security_overwrite_query()`, and `nvdimm_security_store()`.
- Key handling uses Linux encrypted keys, expected to contain `NVDIMM_PASSPHRASE_LEN` decrypted bytes.
- `nvdimm->sec.ops` supplies hardware-specific security callbacks such as `unlock`, `change_key`, `disable`, `erase`, `overwrite`, and `query_overwrite`.
- `key_revalidate` controls whether an already-unlocked DIMM must validate the OS-owned key.

## Control Flow
Unlock obtains the bus lock, checks operation availability and security state, optionally revalidates an already-unlocked DIMM, otherwise requests the DIMM key and calls the hardware unlock op. Sysfs writes parse a command and key IDs, validate operation-specific argument counts, then call freeze/disable/update/erase/overwrite helpers. Overwrite submission marks work pending, holds a device reference, and queues delayed polling; polling reschedules on `-EBUSY` and clears flags plus notifies sysfs on completion.

## Dependencies
The file depends on libnvdimm security flags/ops, bus locking, Linux keyrings and encrypted key payloads, delayed work, sysfs notifications, and ndctl command constants.

## Integration Points
DIMM device attribute code calls `nvdimm_security_store()`. Provider drivers fill `nvdimm->sec.ops` and expose security states. Region activation in `region_devs.c` observes overwrite flags and refuses activation during overwrite.

## Risks
Security state transitions must be serialized under the bus reconfiguration mutex. Incorrect key lookup or payload length handling can turn into false unlock failures or unsafe zero-key operations. Erase and overwrite require inactive DIMMs; racing active users is prevented by `nvdimm->busy` checks. The local source has a duplicated `security_disable()` capability check line.

## Test/Build Signals
Signals include building with key/encrypted-key support, sysfs command parsing tests, missing-key and wrong-key failures, key revalidation behavior, busy-device erase/overwrite rejection, overwrite delayed-work completion, and security-state sysfs notifications.

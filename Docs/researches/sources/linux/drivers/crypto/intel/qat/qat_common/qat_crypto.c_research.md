# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_crypto.c

## Purpose
This file implements the QAT crypto service frontend that creates per-device symmetric and asymmetric ring pairs, selects an instance for callers, and registers the service with the ADF event system.

## Important APIs / Data Structures
- `struct qat_crypto_instance` objects live on `accel_dev->crypto_list` and carry `sym_tx`, `sym_rx`, `pke_tx`, and `pke_rx` rings.
- `qat_crypto_get_instance_node()` chooses the least-loaded started accelerator and least-used instance for the caller’s NUMA node.
- `qat_crypto_vf_dev_config()` validates VF ring-to-service mapping before delegating to `hw_data->dev_config`.
- `qat_crypto_create_instances()` parses ADF config keys and allocates ring pairs for symmetric and asymmetric services.
- `qat_crypto_register()` / `qat_crypto_unregister()` expose the service to the common ADF service registry.

## Control Flow
The event handler reacts mainly to `ADF_EVENT_INIT` and `ADF_EVENT_SHUTDOWN`. Initialization creates instance objects, reads bank IDs and ring sizes from device config, halves configured message counts for TX/RX pairing, and builds four rings per instance with callbacks on the RX side. Runtime users call `qat_crypto_get_instance_node()` to acquire a referenced instance. Shutdown iterates the crypto list, removes rings, drains per-instance refs, and frees the objects.

## Dependencies
- ADF config, device-management, and transport helpers.
- Gen2 hardware-data definitions for the default ring-to-service map.
- QAT algorithm callbacks `qat_alg_callback` and `qat_alg_asym_callback`.

## Integration Points
- Bridges low-level ring provisioning with higher-level symmetric and asymmetric crypto algorithm drivers.
- Uses the `"qat_crypto"` service name in the ADF service table.
- VF setup depends on PF-provided ring/service mapping consistency.

## Risks
- Configuration errors can mis-size or misplace rings, and the code depends on many named config keys being present.
- The VF configuration path hard-fails on unexpected PF mapping, so PF/VF mismatch is a functional deployment risk.
- Reference-count handling mirrors the compression service and must stay balanced across request users.

## Test / Build Signals
- Built into the common QAT crypto service stack.
- Expected runtime signals include successful service registration, successful ring creation for all configured crypto instances, and clean teardown on driver unload.
- VF environments should exercise `qat_crypto_vf_dev_config()` with both matching and mismatching PF mappings.

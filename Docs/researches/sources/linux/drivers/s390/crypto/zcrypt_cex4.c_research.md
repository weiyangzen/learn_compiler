# Research: sources/linux/drivers/s390/crypto/zcrypt_cex4.c

## Purpose
This file implements the AP bus driver binding for CEX4 through CEX8 crypto cards and queues. It classifies cards as accelerator, CCA coprocessor, or EP11 processor, creates zcrypt card/queue objects, assigns operation tables, exposes CCA/EP11 sysfs attributes, and registers AP card and queue drivers.

## Important APIs/Data Structures
Key data includes `zcrypt_cex4_card_ids`, `zcrypt_cex4_queue_ids`, card and queue attribute groups for CCA and EP11, normalized speed-rating tables, and two `ap_driver` instances: `zcrypt_cex4_card_driver` and `zcrypt_cex4_queue_driver`. Public lifecycle functions are `zcrypt_cex4_init()` and `zcrypt_cex4_exit()`. Sysfs show functions expose CCA serial/MKVP values and EP11 API ordinal, firmware version, serial, operation modes, and wrapping-key verification patterns.

## Control Flow
Card probe allocates a `zcrypt_card`, derives type string/user-space type/speed ratings from AP hardware info, sets modulus limits, registers the card, and creates optional CCA or EP11 sysfs groups. Queue probe allocates a `zcrypt_queue`, selects `zcrypt_msgtype50` for accelerator queues, `zcrypt_msgtype6` default for CCA queues, or `zcrypt_msgtype6` EP11 variant for EP11 queues, initializes AP queue state/reply storage, registers the queue, and adds optional queue attributes. Remove paths delete sysfs groups and unregister zcrypt objects. Module init registers card then queue drivers; failure of queue registration unregisters the card driver.

## Dependencies
The file depends on AP bus definitions, zcrypt card/queue APIs, message type 6 and 50 registration lookup, CCA and EP11 helper APIs, sysfs helpers, `bin2hex()`, and Linux module/device-table support.

## Integration Points
This is the bridge between AP hardware discovery and zcrypt request dispatch. The operation choice made in queue probe determines whether later requests use RSA type 50, CCA type 6, or EP11 type 6 handlers. Sysfs attributes call `cca_get_info()`, `ep11_get_card_info()`, and `ep11_get_domain_info()`.

## Risks
Compatibility user-space type mappings intentionally report older device classes for newer CEX7/CEX8 and CCA devices. Sysfs show paths ignore helper return codes in places and may print blanks or default data. Queue remove depends on matching sysfs groups to hardware mode. Incorrect speed tables can affect request distribution.

## Test/Build Signals
`MODULE_DEVICE_TABLE(ap, ...)`, `module_init()`, and `module_exit()` make this a loadable AP driver component. Build requires the message-type and helper headers to be available. Runtime validation needs AP card/queue probe events and sysfs reads for CCA/EP11 attributes.

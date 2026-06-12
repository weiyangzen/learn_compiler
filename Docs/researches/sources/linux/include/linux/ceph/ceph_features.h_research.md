# Research: sources/linux/include/linux/ceph/ceph_features.h

## Purpose
Defines Ceph protocol feature bits, feature-bit incarnation markers, and the default supported/required feature masks advertised by the kernel client. The file is a compatibility contract: it documents when bits were deprecated, retired, or reused so clients do not interpret a reused bit with an old meaning.

## Important APIs/Data Structures
- `CEPH_FEATURE_INCARNATION_1/2/3` reserve marker bits that disambiguate reused feature positions.
- `DEFINE_CEPH_FEATURE`, `DEFINE_CEPH_FEATURE_DEPRECATED`, and `DEFINE_CEPH_FEATURE_RETIRED` declare active, deprecated, or retired feature constants.
- `CEPH_HAVE_FEATURE(x, name)` checks both the feature bit and the incarnation marker.
- `CEPH_FEATURES_SUPPORTED_DEFAULT` is the kernel client's advertised feature set; `CEPH_FEATURES_REQUIRED_DEFAULT` is currently zero.

## Control Flow
This header has no runtime control flow beyond macro expansion. Negotiation code includes these constants, builds supported/required masks, and uses `CEPH_HAVE_FEATURE()` when a bit may have been reused.

## Dependencies
Requires standard integer types and `__maybe_unused` from the kernel compilation environment. It is consumed by Ceph messenger and client negotiation code rather than including other Ceph headers directly.

## Integration Points
Feature masks integrate with connection handshakes, monitor/client version checks, OSD/MDS protocol capability decisions, and auth modes that depend on bits such as `CEPHX_V2` and `MSGR_KEEPALIVE2`.

## Risks
The main risk is semantic drift in reused bits. Testing a bit without its incarnation mask can enable incompatible protocol behavior. Changing `CEPH_FEATURES_SUPPORTED_DEFAULT` can affect interoperability with older monitors, OSDs, or MDS daemons.

## Test/Build Signals
Build failures appear as missing feature constants in Ceph client code. Runtime signals are connection negotiation failures, monitor feature mismatch errors, or unexpected downgrade paths when a required peer capability is absent.

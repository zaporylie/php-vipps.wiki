## Migration from 1.x

In case you're migrating from 1.x you may notice that changes are mostly affecting signatures of Payment API functions. Ex. `initiatePayment` no longer expects the phone number as a hard dependency but it can be provided optionally via the $options array. Instead callback and fallback URLs are required.

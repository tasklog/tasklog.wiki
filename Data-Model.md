## Task Data Fields

* Text
* Status (one of the following:)
  * Incomplete
  * Complete
  * Migrated Forward
  * Migrated Backward
  * Cancelled
* Due Date (YYYY-MM-DD)
* Scheduled Date (YYYY, MM, Week, YYYY-MM-DD)
* Completed Date (YYYY-MM-DD)

```js
const task = {
  text,
  userId,
  status: [
    'DEFAULT',
    'COMPLETE',
    'MIGRATED_FORWARD',
    'MIGRATED_BACKWARD',
    'CANCELLED'
  ],
  due: {
    day,
    month,
    year
  },
  scheduled: {
    day,
    month,
    year
  },
  completed: {
    day,
    month,
    year
  }
}
```